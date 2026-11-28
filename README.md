# Extrator de dados

Brazilian companies exchange two electronic invoice types, and the files do not share one schema. A **NFe** (*Nota Fiscal eletrônica*) is the national goods invoice. A **NFS-e** (*Nota Fiscal de Serviço eletrônica*) is a service invoice, and each city publishes its own XML. Each request sends the XML and a PDF rendition: a **DANFE** (*Documento Auxiliar da Nota Fiscal eletrônica*, the printable goods invoice) or a city service-invoice printout. The API returns one JSON document: parties, line items, taxes, totals, number, and date.

Extraction stays on cached XPath and small parsers. A structure fingerprint that is already in MongoDB is applied with `lxml`: same fields on every request, no provider round-trip, no token spend. When a provider key is set, OpenAI or Gemini runs in two cases: that fingerprint is missing, or the PDF still needs a model because the XML left gaps or the extracted text looks weak. The XPath mapping comes back as validated JSON and is stored, so the next invoice with the same fingerprint is rules again. Cost, latency, and determinism all sit on that split: pay the model to learn a structure once, then execute it locally.

**CNPJ** (14-digit company tax id) and **CPF** (individual tax id) identify the parties. Tax fields follow the document: **ICMS** (state goods tax), **IPI** (federal excise), **ISS** (municipal service tax), **PIS** and **COFINS** (federal contributions).

## Architecture

`POST /process-invoice` requires an `.xml` file and a `.pdf` file. The service detects the invoice type from the XML, extracts both sides, and merges them with XML winning whenever it already has a value.

```mermaid
flowchart TD
  input[Upload XML and PDF]
  validate[Validate bytes and detect NFe or NFS-e]
  hash[Hash the XML structure]
  lookup{XPath mapping in MongoDB}
  rules[Extract fields with XPath]
  llmXml[Ask the LLM for an XPath mapping]
  save[Save the mapping in MongoDB]
  fallback[Use the built-in default XPath]
  pdf[Extract PDF text and regex fields]
  decide{PDF model needed}
  llmPdf[Ask the LLM to parse the PDF text]
  merge[Merge XML over PDF]
  out[JSON response]

  input --> validate --> hash --> lookup
  lookup -->|"cache hit"| rules
  lookup -->|"miss and credentials"| llmXml
  llmXml -->|"mapping validates"| save --> rules
  llmXml -->|"call or save fails"| fallback --> rules
  lookup -->|"miss and no credentials"| fallback
  rules --> pdf --> decide
  decide -->|"XML gaps or weak text, with credentials"| llmPdf --> merge
  decide -->|"model skipped"| merge
  rules --> merge
  merge --> out
```

1. **Validate.** Each file must use the right extension and stay under `MAX_UPLOAD_BYTES` (default 15 MiB). The XML must parse. The PDF must start with `%PDF`.
2. **Detect the type.** `detect_invoice_type` looks at the national NFe namespace (`http://www.portalfiscal.inf.br/nfe`), tag names, and NFS-e hints such as `PrestadorServico`, `TomadorServico`, `Servico`, and ISS-related tags (ABRASF-style municipal XML and close variants). An ambiguous tree that still contains `infNFe` is treated as NFe. A document with no signal defaults to NFe.
3. **Fingerprint the XML.** `compute_structure_hash` walks every element as `depth:localName`. The SHA-256 payload is the invoice type, then the schema version (`infNFe/@versao` for NFe; `versao` / `Versao` / `version` on `InfNfse` or `Nfse` for NFS-e), then that walk. Text values are ignored. Repeating siblings are included, so two NFe files that differ only by the number of `<det>` lines do not share a hash.
4. **Cached XPath, then the model.** MongoDB collection `xml_mappings` is queried by `structure_hash` and `invoice_type`. Documents stored before `invoice_type` existed are read only on the NFe path. A valid cached document is applied with `lxml` (`extraction_sources.xml_mapping = "cached"`). On a miss or an invalid cached document, a configured API key sends a reduced XML sample to the model: a `<det>` count hint, then head and tail, capped at 18,000 characters. The reply must validate as `XPathDiscoveryLLMResponse` (NFe) or `NfseXPathMapping` (NFS-e). The prompts ask for `local-name()` so namespace prefixes do not matter. A successful reply is upserted, then executed (`"llm"`). The built-in default XPaths run when there is no key or when the provider call fails, and that path reports `mapping_source` `default`. If the MongoDB upsert throws after a successful completion, the handler also applies the default XPaths, but `used_llm` stays true and `mapping_source` stays `llm`, because those flags are set before the write. Defaults are never written to MongoDB.
5. **Read the PDF.** Text comes from pdfplumber (`layout=True`). If that text is shorter than 60 characters, PyMuPDF runs and the longer string is kept. A regex pass pulls CNPJ values, a date, and an invoice number (NFS-e patterns look for `Número`, `NFS-e`, and RPS). Line items and totals stay empty on this pass. An in-memory LRU on `PdfProcessor`, keyed by invoice type, `pdf_llm_input`, and the SHA-256 of the file, can replay a previous result. FastAPI constructs a new processor per request, so that cache does not survive the request. Details are in [Design decisions & trade-offs](#design-decisions--trade-offs).
6. **Call the PDF model only when the rules ask for it.** The quality score is a 0–1 heuristic from printable ratio, text density, and the presence of a CNPJ, a date, a `R$` amount, and, for NFS-e, “ISS” or “servi” / “presta”. Text shorter than 200 characters is halved, then the score is capped at 1. When the XML already filled issuer, receiver, number, date, total, and items, the PDF model runs only if the score is below **0.45** (NFe) or **0.42** (NFS-e). When any of those XML fields is missing, the model is requested as well: the regex path creates no line items, so `det_items == 0` is always true and the 0.48 (NFS-e) / 0.50 (NFe) comparisons on that branch never get to refuse the call. `skip_llm` (available on `POST /extract-pdf`) suppresses the call. With no API key, the PDF result stays on the regex fields. The model receives truncated text (default 24,000 characters). The PDF bytes stay on the server. `pdf_llm_input=pdf` is reserved: the service keeps the text path and adds the warning `pdf_llm_input_mode_pdf_not_implemented: using extracted text`.
7. **Merge and record.** Non-empty XML fields override the PDF. If the XML has any line items, those items are kept as a whole. PDF ISS fills `taxes.iss` only when the XML has no ISS. A free-text PDF tax note is appended to `warnings` when the XML tax block has no raw values. ICMS, IPI, PIS, and COFINS on the response come from the XML. With `STORE_PROCESSED_METADATA=true` (the default), a metadata row is inserted into `processed_invoices`: request id, file hashes, structure hash, type, `used_llm_xml`, `used_llm_pdf`, status, and timestamp. A failed insert is logged and the response is still returned.

The optional `POST /extract-pdf` route runs only the PDF branch. It is registered when `ENABLE_PDF_EXTRACT_ENDPOINT=true` at process start. `simulate_xml_complete` feeds the same coverage check a full or empty XML side.

LLM calls go through `AIService.complete_json`, which validates the JSON against a Pydantic model. `LLM_PROVIDER=openai` (default) uses an OpenAI-compatible Chat Completions endpoint with `response_format: json_object`. `LLM_PROVIDER=gemini` uses Google AI Studio `generateContent` with `responseMimeType: application/json`. Default temperature is `0.0`.

`GET /health` is process liveness. `GET /ready` pings MongoDB and returns 503 when the ping fails (`TESTING=true` skips the ping). `GET /metrics` is Prometheus output when `ENABLE_METRICS=true`. Optional OpenTelemetry traces (FastAPI, HTTPX, PyMongo) export over OTLP HTTP when `ENABLE_OTEL=true` and `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` is set. The runbook [`docs/observabilidade.md`](docs/observabilidade.md) is in Portuguese.

## Tech stack

| Layer | Choice |
| --- | --- |
| Language | Python 3.11+ (`.python-version` and the Docker image are 3.12) |
| HTTP | FastAPI, Uvicorn, Pydantic v2, pydantic-settings |
| XML | lxml |
| PDF text | pdfplumber, PyMuPDF |
| Database | MongoDB 7 (Motor async driver). Collections: `xml_mappings`, `processed_invoices` |
| Models | OpenAI Chat Completions, or any compatible base URL; Google Gemini |
| HTTP client | httpx |
| Observability | JSON logs with `X-Request-ID`, prometheus-fastapi-instrumentator, OpenTelemetry OTLP/HTTP |
| Tests | pytest, pytest-asyncio |
| Packaging | hatchling (`pyproject.toml`). `uv.lock` is checked in. The Docker image installs with pip |

## API

Interactive docs: [Swagger UI](http://localhost:8000/docs) (`/docs`) and ReDoc (`/redoc`). Every response echoes `X-Request-ID` (the request header, or a generated UUID).

| Method | Path | When |
| --- | --- | --- |
| `POST` | `/process-invoice` | Always. Multipart: `xml_file` (`.xml`), `pdf_file` (`.pdf`), optional form field `pdf_llm_input` (`text` or `pdf`, default `text`) |
| `POST` | `/extract-pdf` | Only if `ENABLE_PDF_EXTRACT_ENDPOINT=true` at startup. Multipart `pdf_file`. Query: `invoice_type` (`nfe` \| `nfse`), `skip_llm`, `simulate_xml_complete`, `pdf_llm_input` |
| `GET` | `/health` | Liveness. `{"status":"ok"}` |
| `GET` | `/ready` | Readiness. `{"status":"ready"}`, or `503` with `database_unavailable` |
| `GET` | `/metrics` | Prometheus, when `ENABLE_METRICS=true` (the default) |

`POST /process-invoice` returns **400** (empty or malformed XML, PDF missing the `%PDF` header), **413** (over the size limit), **422** (wrong extension or invalid body), and **500** (unexpected failure while processing). Error bodies use `{"detail": ...}`.

```bash
curl -s -X POST "http://localhost:8000/process-invoice" \
  -H "X-Request-ID: demo-1" \
  -F "xml_file=@invoice.xml;type=application/xml" \
  -F "pdf_file=@invoice.pdf;type=application/pdf" \
  -F "pdf_llm_input=text"
```

```bash
curl -s -X POST "http://localhost:8000/extract-pdf?invoice_type=nfse&skip_llm=true&simulate_xml_complete=false&pdf_llm_input=text" \
  -F "pdf_file=@service-invoice.pdf;type=application/pdf"
```

### `POST /process-invoice` response

| Field | Meaning |
| --- | --- |
| `invoice_type` | `nfe` or `nfse` |
| `issuer`, `receiver` | Seller/provider and buyer/client. `name`, `cnpj`, `cpf`, `address` |
| `items` | Product lines (NFe) or service lines (NFS-e): code, description, NCM (goods only), quantity, unit, unit value, total |
| `total_value`, `liquid_value` | Gross total, and net total when the document has a distinct one |
| `taxes` | `icms`, `ipi`, `iss`, `pis`, `cofins`, `total_taxes`, plus `raw` tag/value pairs from the XML tax block |
| `date`, `invoice_number` | Issue date (or competence, when that is what the XML mapped) and the invoice number |
| `structure_hash` | The XML fingerprint |
| `used_llm_xml`, `used_llm_pdf` | Whether that side called the model on this request |
| `extraction_sources` | `xml_mapping`: `cached`, `llm`, or `default`. `pdf`: `deterministic` or `llm` |
| `warnings` | Partial PDF failures, the reserved `pdf` input mode, a PDF tax note |
| `llm_extracted` | Structured PDF model output. `null` unless `used_llm_pdf` is true |
| `field_confidence` | Present on the schema. The merge always sets it to `null` |

Sample XML for local calls lives in [`tests/fixtures/minimal_nfe.xml`](tests/fixtures/minimal_nfe.xml) and [`tests/fixtures/minimal_nfse.xml`](tests/fixtures/minimal_nfse.xml).

`POST /extract-pdf` returns the PDF side only, including `quality_score`, `extraction_mode`, and `raw_text` truncated to `PDF_RAW_TEXT_MAX_CHARS` (default 100,000 characters). `raw_text` stays on that route; `/process-invoice` omits it.

## Run locally

MongoDB has to be reachable. Docker Compose starts MongoDB 7 and the API together. Python 3.11 or newer is required for a venv install.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

`python main.py` serves the same app on port 8000 without reload. With `uv` installed, `uv sync --extra dev` uses the checked-in `uv.lock`; the image itself installs from `pyproject.toml` with pip. `get_settings` is cached for the life of the process, so environment changes apply on the next start.

Leave `OPENAI_API_KEY` and `GEMINI_API_KEY` empty to run on cached and default XPath plus PDF regex only.

### Docker Compose

```bash
docker compose up --build
```

Compose reads a gitignored `.env` for interpolation. The API container always receives `MONGODB_URL=mongodb://mongo:27017`. Set `OPENAI_API_KEY` or `GEMINI_API_KEY` and `LLM_PROVIDER` in `.env` when you want model calls. Do not commit that file.

Inside Compose, `ENABLE_PDF_EXTRACT_ENDPOINT` defaults to **true** so `POST /extract-pdf` shows up in Swagger. In [`.env.example`](.env.example) the default is **false**. Set `ENABLE_PDF_EXTRACT_ENDPOINT=false` in `.env` to turn the route off under Compose. The flag is read at import time; restart the process after changing it.

`PDF_RAW_TEXT_MAX_CHARS` is not passed through `docker-compose.yml`. The container uses the code default of 100,000 unless you add the variable to the service environment.

| URL | |
| --- | --- |
| API | http://localhost:8000 |
| Swagger | http://localhost:8000/docs |
| Health | `GET /health` |
| Readiness | `GET /ready` |
| Metrics | `GET /metrics` when enabled |

The image runs `python:3.12-slim`, listens on port 8000, and healthchecks `GET /health`.

### Environment variables

Names match [`.env.example`](.env.example). Values below are the application defaults. No secrets belong in the repo; leave API keys blank in the example file.

| Variable | Default | Role |
| --- | --- | --- |
| `MONGODB_URL` | `mongodb://localhost:27017` | MongoDB URI. Compose overrides this for the API service |
| `MONGODB_DB` | `nfe_processor` | Database name |
| `LLM_PROVIDER` | `openai` | `openai` or `gemini` |
| `OPENAI_API_KEY` | empty | Used when the provider is `openai`. Empty means no model calls in that mode |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | Chat Completions base URL, including compatible gateways |
| `OPENAI_MODEL` | `gpt-4o-mini` | Model name |
| `GEMINI_API_KEY` | empty | Used when the provider is `gemini` |
| `GEMINI_MODEL` | `gemini-2.0-flash` | Model name |
| `GEMINI_BASE_URL` | `https://generativelanguage.googleapis.com` | Gemini REST base URL |
| `MAX_UPLOAD_BYTES` | `15728640` | Per-file upload limit |
| `PDF_CACHE_MAX_ENTRIES` | `256` | Cap on the in-memory PDF LRU |
| `PDF_RAW_TEXT_MAX_CHARS` | `100000` | Truncation of `raw_text` on the PDF-only response |
| `STORE_PROCESSED_METADATA` | `true` | Insert a metadata row into `processed_invoices` |
| `ENABLE_PDF_EXTRACT_ENDPOINT` | `false` | Register `POST /extract-pdf`. Compose defaults this to `true` |
| `TESTING` | `false` | `true` skips the MongoDB connection in the app lifespan (pytest) |
| `LOG_LEVEL` | `INFO` | Log level |
| `LOG_JSON` | `true` | JSON logs on stdout. `false` switches to text logs that still include `request_id` |
| `ENABLE_METRICS` | `true` | Expose `GET /metrics` |
| `ENABLE_OTEL` | `false` | Turn on OpenTelemetry instrumentation |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | empty | Full OTLP HTTP traces URL, for example `http://tempo:4318/v1/traces`. Empty means spans are not exported |
| `OTEL_SERVICE_NAME` | `extrator-de-dados` | `service.name` on the OTEL resource |

These settings are environment variables too, and they are omitted from `.env.example`:

| Variable | Default | Role |
| --- | --- | --- |
| `LLM_TEMPERATURE` | `0.0` | Sampling temperature for both providers |
| `LLM_MAX_TOKENS` | `4096` | Completion cap. XML discovery calls pass 2048 |
| `LLM_MAX_INPUT_CHARS` | `24000` | User-prompt truncation (head and tail kept) |
| `LLM_TIMEOUT_SECONDS` | `120` | httpx timeout for the provider call |

On startup the app pings MongoDB, tries to drop `xml_mappings` indexes named `structure_hash_1` and `structure_hash`, and ensures a unique index named `structure_hash_invoice_type_1` on `(structure_hash, invoice_type)` plus an index on `processed_invoices.created_at`.

## Tests

```bash
TESTING=1 STORE_PROCESSED_METADATA=false pytest -q
```

`tests/conftest.py` sets `TESTING=true` and `STORE_PROCESSED_METADATA=false` before the app is imported, replaces MongoDB and the model client with fakes, and builds a one-page PDF in memory. No API key and no running database are required.

## Results

Counted from this repository. Nothing else in the tree reports quality, hit rate, or spend.

- **45** pytest tests in **11** modules: `test_ai_service`, `test_api_invoice`, `test_extract_pdf`, `test_fingerprint`, `test_observability`, `test_openapi`, `test_pdf_llm_mapping`, `test_pdf_nfse_invoice_number`, `test_pdf_processor`, `test_pdf_raw_text_truncation`, `test_xml_extract`.
- **2** XML fixtures, [`tests/fixtures/minimal_nfe.xml`](tests/fixtures/minimal_nfe.xml) and [`tests/fixtures/minimal_nfse.xml`](tests/fixtures/minimal_nfse.xml). The PDF in the suite is generated in [`tests/conftest.py`](tests/conftest.py), not stored as a file.
- The default XPath mappings are asserted on those two fixtures. The NFe sample expects invoice number `12345`, total `20.0`, and ICMS `3.0`. The NFS-e sample expects number `888888`, total `150.0`, and ISS `3.0`. Those are regression checks on two synthetic documents.

No eval script, labeled corpus, or token-usage log exists in the repo. These three figures are unknown:

- TODO: `[X]% of documents resolved without LLM`
- TODO: `avg LLM cost per document $[X]`
- TODO: `field accuracy [X]% on [N] docs`

`processed_invoices` already stores `used_llm_xml` and `used_llm_pdf`, which is enough to compute the first percentage on a real corpus. Splitting “served from cache” from “served by the built-in default XPath” needs `extraction_sources` on that row as well. Both provider clients read the message text and leave the provider `usage` object untouched, so dollar cost needs those token counts persisted first. Field accuracy needs a labeled set; the two fixtures above only lock the parser.

## Design decisions & trade-offs

**The model writes a rule, then steps aside.** A cache hit is an `lxml` query. A cache miss with credentials spends one structured completion to produce XPaths, then persists them under the structure hash. The next invoice with that fingerprint is extracted locally, with no provider call. Sampling temperature applies only to those completions, and it defaults to `0.0`. The built-in NFe mapping targets the usual national tags (`emit`, `dest`, `nNF`, `dhEmi` / `dEmi`, `vNF`, `det`, and the product children). The built-in NFS-e mapping targets ABRASF-style tags (`PrestadorServico`, `TomadorServico`, `Numero`, `DataEmissao`, `ValorServicos`, `ValorIss`, `Discriminacao`). Defaults cover a missing key or a failed call. They are kept out of MongoDB, so a later successful call can still store a learned mapping.

**The fingerprint is stricter than a “layout family”.** Because every element occurrence is part of the hash, item count and optional branches change the key. Identical business layouts with different line counts each pay for their own first model call. I kept value text out of the hash so two invoices with the same tree and different CNPJs still share a mapping.

**Standard NFe still calls the model on first sight.** On a miss with a key, the first action is the completion. The built-in mapping runs after a failure, or when no key is set. A normal NFe 4.00 file, which the default XPaths already extract in tests, still spends a completion the first time that exact tree appears. The second document with the same hash is local.

**PDF regex is a thin net.** It recovers CNPJs, one date, and an invoice number. Money and line items on the PDF side come from the model. When both sides produced a party field, the regex value is kept and the model fills holes. When the model ran, invoice number, date, and totals prefer the model. The public PDF source is then `llm` for the whole side, including fields that still came from regex.

**Incomplete XML always asks for a PDF model call.** The quality thresholds 0.48 (NFS-e) and 0.50 (NFe) sit next to `det_items == 0`. The deterministic parser never builds items, so any hole in XML coverage requests the model even when the PDF text looks fine. The thresholds that actually gate a call are 0.45 and 0.42, and only after the XML side is complete. A scanned PDF still scores badly: there is no OCR, and both extractors return little or no text, so the model sees a short string.

**`pdf_llm_input=pdf` still sends text.** The system prompt talks about OCR text. The pipeline has no OCR engine. Callers who pass `pdf` get the extracted string and the warning `pdf_llm_input_mode_pdf_not_implemented: using extracted text`.

**Merge prefers a filled XML field.** The PDF fills gaps, and the only tax amount copied from the PDF is ISS. Other tax numbers the PDF model may return are kept only when they sit inside the free-text tax note.

**Provider failures degrade to rules.** An invalid cached mapping is discarded and the discovery step runs again. A provider error on the XML path uses the default XPath. A provider error on the PDF path returns the regex result and appends `pdf_llm_error` to `warnings`. Metadata-insert failures are logged and do not change the HTTP status.

**The PDF LRU is real code with request scope.** The key is `{invoice_type}:{llm_input_mode}:{sha256}` and the cap is `PDF_CACHE_MAX_ENTRIES`. `get_pdf_processor` returns a new `PdfProcessor` per request, and the key does not include XML coverage or `skip_llm`. As wired today, the cache cannot deduplicate work across HTTP calls. A process-wide cache with this key would also replay a result that was computed for a different XML coverage.

**`field_confidence` is schema only.** `merge_invoice` sets it to `null` on every response.

**Observability sits beside extraction.** With `LOG_JSON=true` (the default), each log event is one JSON line and carries `request_id`. Every request also logs `http_request` with method, path, status, and `duration_ms`. Prometheus scrapes `/metrics`. Traces export when an OTLP URL is configured. `ENABLE_OTEL=true` with an empty URL instruments FastAPI, HTTPX, and PyMongo and exports nothing. PDF text extraction (pdfplumber and PyMuPDF) runs synchronously inside the async request.

## What I'd do next

1. **Collapse repeated siblings in the structure hash**, then measure how many fewer `xml_mappings` keys and model calls a real batch produces. Keep the schema version and the invoice type in the key.
2. **Run the built-in XPath on a cache miss before calling the model.** If issuer, receiver, number, date, total, and items are already filled, persist that default mapping (or just return it) and skip the completion. National NFe would then stay on rules even on the first request.
3. **Make the PDF cache process-wide or remove it.** Include XML coverage and `skip_llm` in the key. While it lives on a per-request object, `PDF_CACHE_MAX_ENTRIES` has no effect on the API.
4. **Record token usage.** Read `usage` from Chat Completions and `usageMetadata` from Gemini, and store model name plus token counts on `processed_invoices` next to the existing `used_llm_*` flags. Also store `extraction_sources`. That is what the [Results](#results) placeholders need.
5. **Add a labeled eval.** A JSONL of real XML and PDF pairs with gold parties, number, date, totals, taxes, and items, scored with exact ids, a 0.01 tolerance on money, and item count. Run it cold (empty `xml_mappings`) and warm. The two synthetic fixtures are the regression suite, not that eval. Include municipal NFS-e variants and a scanned PDF.
6. **Give image-only PDFs a real path.** Implement the reserved `pdf_llm_input=pdf` mode with a vision-capable request, or add an OCR step in front of the text model. Until then, scanned DANFEs reach the model with almost empty text.
7. **Teach the PDF regex to emit items, or delete the dead quality clause.** Today `det_items == 0` forces a model call whenever the XML is incomplete, so the 0.48 and 0.50 thresholds never decide anything.
8. **Reset `used_llm` and `mapping_source` when the MongoDB upsert fails.** Both XML handlers set those flags before `upsert_mapping`. If the write throws, the `except` block swaps in the default mapping and leaves the flags looking like the model mapping was applied.
9. **Move PDF text extraction off the event loop** (`asyncio.to_thread` or a worker). pdfplumber on a multi-page DANFE blocks other requests.
10. **Fill `field_confidence` or drop it from the public schema**, and delete or wire `app/services/invoice_processors.py`. The router uses `XmlProcessor`; that parallel dispatcher is unused.

## Project layout

```
app/
  main.py                 # FastAPI app, request id, lifespan
  config.py               # Settings
  observability.py        # Prometheus and OTLP
  api/routers/            # /process-invoice, /health, /ready, /extract-pdf
  api/deps.py             # Mongo, AIService, processors
  services/               # type detection, NFe/NFS-e XPath, PDF, merge, prompts
  models/                 # response and LLM schemas
  db/                     # Motor client and repositories
  utils/                  # structure hash, XML sample, hashing, logs
docs/observabilidade.md   # observability runbook (Portuguese)
tests/                    # pytest suite and two XML fixtures
docker-compose.yml
Dockerfile
```
