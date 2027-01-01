# Invoice Review for Indian CA Firms

Upload a GST invoice or receipt. The app reads it, checks it against GST rules, and shows where on
the page each value came from. Clean bills are ready to approve. Doubtful ones go to a person, with
the problem explained.

**[Live app](https://invoice-review-3f8r.onrender.com/)** (password on request) ·
[Test results](evaluation/results-2026-11-02-test.md) ·
[Sample bills](samples/generated/)

<!-- Demo video: add this line here when it is ready: **[Watch the demo video](VIDEO_URL)** -->

The server sleeps when nobody uses it, so the first visit can take about a minute.

![A bill with a wrong GSTIN: the value is marked on the page, the error is explained and a correction is suggested](docs/images/review.png)

*The vendor GSTIN on this bill fails its checksum. The app marks it in red on the page, suggests the
likely correct one, and blocks approval until a person decides.*

## Why

An accounts executive at a small CA firm types 150 to 300 bills a day into Tally or Excel by hand.
The mistakes that cost the client money are easy to miss when tired: a wrong GSTIN, a wrong tax
split, totals that do not add up, the same bill sent twice. This project prepares each bill, so the
person only checks and decides. The firm and the numbers come from a
[fictional client brief](docs/client-brief.md).

> Models extract evidence. Code decides policy. The human owns the decision.

## Results

Measured on 12 synthetic bills that were kept aside and not used for tuning (Gemini
`gemini-3.5-flash-lite`, one run, 2 November 2026).

| | Result |
|---|---|
| Header fields read correctly (GSTIN, date, tax, total ...) | **100%** (148 of 148) |
| Bills given the right status (ready or needs review) | **100%** (12 of 12) |
| Bills with a blocking error that were marked ready | **0** (of 2 such bills) |
| Right ledger suggested | **91.7%** (11 of 12) |
| Line items read correctly | **86.7%** (26 of 30) |
| Model calls per bill | 2 |

These are small numbers on clean, generated bills, so read them as a rough guide. One bill is 8% of a
result, only 2 bills had a blocking error, and real client bills will be harder. On the 18 bills used
for tuning, header fields were 99.0% correct. Full tables: [test](evaluation/results-2026-11-02-test.md),
[tuning](evaluation/results-2026-11-02-dev.md). Method: [evaluation](docs/evaluation.md).

## How it works

```mermaid
flowchart LR
    A["Bill<br/>PDF / photo"] --> B["Words + boxes<br/>PDF text / OCR"]
    B --> C["LLM extracts fields<br/>+ evidence word IDs"]
    C --> D["Code verifies,<br/>normalises, validates"]
    D --> L["LLM suggests ledger<br/>from fixed catalog"]
    L --> E{"Clean?"}
    E -- yes --> F["ready<br/>one-click approve"]
    E -- no --> G["needs_review<br/>human fixes"]
    F --> H["Excel / CSV"]
    G --> F
```

1. **Read the page.** Code takes the words and their positions from the PDF text. Scans and photos
   go through OCR (RapidOCR). This runs locally.
2. **Extract.** Gemini gets the numbered words and returns each value with the IDs of the words that
   prove it.
3. **Check the evidence in code.** If a value is not in the words it points to, it is not trusted.
   The box on the page is built from those words, never drawn by the model.
4. **Apply the GST rules in code.** GSTIN checksum, CGST / SGST / IGST split, totals, dates,
   duplicates, and whether the bill is addressed to this client.
5. **Read again when in doubt.** If a required field is missing or unsure, a second reading looks at
   the page image, and differences are shown.
6. **Suggest a ledger** from a fixed list. The reviewer picks the final one.
7. **A person decides.** They fix, approve or reject. If the supplier made the mistake, the app drafts
   a correction email, but never sends it. Approved bills are exported to Excel or CSV.

![The inbox: ready bills can be approved together, the others need a review](docs/images/inbox.png)

More detail: [architecture](docs/architecture.md), [policy rules](docs/policy-rules.md).

## Stack

| Part | Choice |
|---|---|
| Backend | Python 3.12, FastAPI, Pydantic, SQLAlchemy, SQLite |
| Reading | PyMuPDF (PDF text, page images), RapidOCR (scans, photos) |
| Model | Gemini Flash-Lite on the free tier, through pydantic-ai |
| GSTIN check | python-stdnum, offline |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Deployment | One Docker image (app and API) on Render |

## Decisions and trade-offs

- **The model must show its evidence.** A model can return a value that is not on the page. Word IDs
  let code check every value, at the cost of an extra matching step.
- **Rules are code, not prompts.** A checksum or a sum has one right answer, so it is tested Python
  and not a question to a model.
- **Approval is blocked on the server.** A bill with an open blocking error, or without a ledger,
  cannot be approved, even if someone calls the API directly.
- **Everything runs inside the upload request.** There is no queue. This is simple and enough for one
  reviewer, but each upload takes several seconds or more.
- **Free tools only.** No paid document service, so confidence and page positions had to be built here.

All decisions with their reasons: [decision log](docs/decisions.md).

## What went wrong

- **A tilted scan mixed up the columns.** OCR returned the amount before the rate, and the model
  swapped them. The sum rule caught it. Code now measures the tilt and rebuilds the rows first.
- **The client's GSTIN was read as the vendor's.** One bill had no vendor GSTIN, and it ended as
  "ready". A new rule now blocks a bill where vendor and client are the same.
- **The second reading did not help on the test bills.** They were too clean, so it never ran. Forcing
  it on every bill cost one more call and changed no score.
- **Scans do not fit on the free server.** OCR needs up to about 1 GB of memory, and the free plan has 512 MB.

## Limits

- **On the live app, use PDFs with real text** (samples 01-09, 13-18, 23-26). A scan or photo is
  expected to crash the free server. They work when you run the project yourself.
- **The live app keeps nothing.** Bills and reviews are lost when the server restarts.
- **Use only fictional or fully redacted bills.** Free model APIs may use the data for training.
- **A wrong rate in a line item can pass.** On one blurred scan `2,650.00` was read as `2.65`, and no
  rule checks that quantity times rate equals the amount.
- Not tested: real client bills, Hindi bills, handwriting.
- It does not check a GSTIN on the GST portal, file returns or give tax advice.

## Run it yourself

You need Python 3.12, [uv](https://docs.astral.sh/uv/), Node.js 22 or newer, pnpm, and a free
[Gemini API key](https://aistudio.google.com/apikey).

```bash
cd backend
cp .env.example .env            # set GEMINI_API_KEY and GEMINI_MODEL=gemini-3.5-flash-lite
uv sync --locked
uv run --locked --no-sync uvicorn app.main:create_app --factory --reload --port 8000
```

In a second terminal:

```bash
cd frontend
cp .env.example .env
pnpm install --frozen-lockfile
pnpm dev                        # http://localhost:5173
```

Then upload `samples/generated/05-invalid-vendor-gstin.pdf` for the client Shree Ganesh Traders to see
the screen above.

Or use Docker, from the repo root, after creating `backend/.env`:

```bash
docker build -t invoice-review .
docker run --rm -p 8000:8000 --env-file backend/.env invoice-review   # http://localhost:8000
```

Tests need no model calls: `cd backend && uv run --locked --no-sync pytest`.

The login page is off by default. To turn it on, set `APP_ACCESS_PASSWORD` and `APP_SESSION_SECRET`
in `backend/.env`. To deploy on Render, use [`render.yaml`](render.yaml). More commands are in
[CLAUDE.md](CLAUDE.md).

## Docs

| Doc | Contents |
|---|---|
| [Client brief](docs/client-brief.md) | Who it is for, the problem, scope |
| [Policy rules](docs/policy-rules.md) | GST validation rules, statuses, confidence |
| [Architecture](docs/architecture.md) | Diagrams: components, pipeline, request flow, lifecycle, data model |
| [API and pipeline](docs/api-and-pipeline.md) | Endpoints, response shape, status codes, pipeline steps |
| [Tech stack](docs/tech-stack.md) | Tools compared with the reference build |
| [Free-tier limits](docs/free-tier-limits.md) | API calls per document, quotas, behaviour at the limit |
| [Decisions](docs/decisions.md) | Why each major choice was made |
| [Evaluation](docs/evaluation.md) | Corpus, metrics, experiments |
| [Security](docs/security.md) | Threats and checklist |
| [Roadmap](docs/roadmap.md) | Milestones and exit criteria |
| [Todos](docs/todos.md) | Step-by-step checklist and progress |
| [Build-along](docs/build-along.md) | Step-by-step build log |

## Background

Project 1 of the [100 Days of AI Engineering](https://ai-engineer-roadmap-2026.vercel.app/100-days/projects/)
roadmap. The structure follows Dave Ebbelaar's
[e2e-invoice-review](https://github.com/daveebbelaar/e2e-invoice-review), rebuilt with free tools
instead of Azure and Indian GST instead of EU VAT.
