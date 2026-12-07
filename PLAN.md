# Unclaimed — Benefit Eligibility Assistant

A retrieval-augmented assistant that reads government benefit-program documents and tells a person exactly which programs they qualify for, the benefit amount, and the documents they're missing to claim it — with every answer cited back to the source document.

---

## 1. Problem

Thousands of national and regional benefit programs exist. Most eligible people never claim them because the eligibility rules and document requirements are buried in bureaucratic PDFs and scattered portals. The information exists; it is unreadable and un-navigable for the people it's meant for.

## 2. User

One of:
- A gig worker / farmer / small shopkeeper checking what they're owed.
- A volunteer or nonprofit field worker helping several such people.

Not "citizens" in the abstract. One person trying to get money the government already set aside for them.

## 3. What it does

- Takes a plain-language description of a person's situation ("24-year-old rideshare driver, married, one child").
- Returns the programs they likely qualify for, each with: program name, benefit (amount / entitlement), eligibility match, and the exact documents required to claim.
- Cites the source program document for every claim it makes, so answers are grounded, not invented.
- Flags what information is still missing to decide eligibility ("need: annual income, land ownership").
- Handles follow-up questions in the same conversation ("what about my wife?").

---

## 4. Architecture

Three stages. Every RAG system is these three.

```
INGEST (one-time, offline)
  program PDFs ──► extract text ──► chunk ──► embed ──► store vectors + metadata
                                                         (ChromaDB)

QUERY (per request)
  user question ──► embed ──► similarity search in ChromaDB ──► top-k chunks
        │                                                          │
        └──────────────────────────┬───────────────────────────────┘
                                    ▼
                         prompt = question + retrieved chunks
                                    ▼
                               LLM generates
                                    ▼
                     answer + cited source chunks  ──►  user
```

- **Ingest** is a script you run when documents change. Output lives in a local Chroma store, kept out of git.
- **Query** is the live path: embed → retrieve → generate. No model training, ever.
- **Grounding rule:** the LLM answers *only* from retrieved chunks and names the file and page each program came from. If nothing relevant is retrieved, the LLM isn't called.
- **Code decides eligibility:** the LLM fills in yes / no / unknown for each rule it finds; `eligibility()` turns those into the verdict, and a citation counts only if that page was retrieved.

---

## 5. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Language | Python 3.12 | Best RAG ecosystem |
| API | FastAPI + Uvicorn | Serves the API and the frontend |
| Vector store | ChromaDB (local, persistent, cosine) | Zero infra, free, runs on your machine |
| Embeddings | `all-MiniLM-L6-v2` via Chroma's built-in ONNX build | Local and free, no torch install |
| PDF parsing | `pypdf` | Text extraction, page by page |
| Chunking | Hand-rolled (`rag/chunker.py`, ~600 tokens with overlap) | Small, no framework |
| LLM | Local via Ollama (`qwen3:14b-q4_K_M`), JSON output constrained by a schema | Free, private, swappable in one function |
| Frontend | Plain HTML + JS + CSS | No build step |

Swap points, kept behind single functions so nothing else changes:
- `embed(text)` — change the embedding model here.
- `generate(question, chunks)` — change the LLM provider here.
- `load_documents(path)` — change the document source here (this is your re-skin point).

---

## 6. Repo structure

```
unclaimed/
├── README.md
├── requirements.txt
├── .env.example            # OLLAMA_URL, MODEL_NAME
├── .gitignore              # venv, .env, chroma_store/, __pycache__
├── docs/                   # source program PDFs (kept out of git)
├── chroma_store/           # generated vector DB (kept out of git)
├── ingest.py               # PDF → chunks → embeddings → Chroma
├── app.py                  # FastAPI app, /ask endpoint
├── rag/
│   ├── __init__.py
│   ├── loader.py           # load_documents, extract text
│   ├── chunker.py          # split text into chunks
│   ├── store.py            # Chroma client, add + query
│   ├── embed.py            # embed(text)
│   └── generate.py         # generate(question, chunks) → answer + citations
├── prompts/
│   └── answer.txt          # the grounding prompt template
├── frontend/
│   ├── index.html
│   ├── app.js
│   └── style.css
├── evals/
│   ├── cases.jsonl         # 25 test people, graded by code
│   ├── corpus/             # 12 fictional programs (also `ingest.py --sample`)
│   ├── run_eval.py
│   └── results/            # every version's results and what changed
└── tests/
    ├── test_retrieval.py   # chunking, retrieval, eligibility, citations, streaming parser
    └── test_eval_grader.py
```

---

## 7. Data model

Each stored chunk carries metadata so answers can cite and filter:

```json
{
  "id": "farm-income-support_chunk_014",
  "text": "Beneficiaries ... income support of 6000 per year ...",
  "metadata": {
    "program_name": "Farm Income Support",
    "source_file": "farm-income-support.pdf",
    "page": 2,
    "region": "national",
    "category": "agriculture"
  }
}
```

Metadata lets you (a) cite program + page in the answer, and (b) later filter retrieval by region or category.

---

## 8. API

**`POST /ask`**
```json
// request
{ "question": "24 year old rideshare driver, married, one kid",
  "history": [] }

// response
{
  "answer": "You likely qualify for 2 programs ...",
  "programs": [
    { "program_name": "...", "benefit": "...", "why_you_match": "...",
      "documents_required": ["..."], "source_file": "...", "page": 2,
      "eligibility": "meets_all_rules | some_facts_unknown", "cited": true }
  ],
  "sources": [
    { "program_name": "...", "source_file": "...", "page": 2 }
  ],
  "missing_info": ["annual income", "household size"]
}
```

**`POST /ask/stream`** — same request; newline-delimited JSON events (`start`, `checked`, one `program` per card, then `done` or `error`), so the page shows each program as soon as it's checked.

**`GET /regions`** — the regions in the store, for the "Where you live" picker.

**`GET /health`** — returns ok + chunk count in the store (proves ingest ran).

---

## 9. The grounding prompt (the part that makes or breaks it)

Stored in `prompts/answer.txt`. It tells the model to use only the excerpts, and for every program in them to fill in:

- `who_its_for`: the group the program is for, and whether the person (or a household member) is in it
- `who_can_apply` / `who_cannot_apply`: each rule as stated, what the person said about it, and yes / no / unknown
- the benefit, why they match, documents required, and the file and page

The output is constrained to that JSON schema. Code then decides the verdict, drops programs the person fails, and marks a citation verified only if that page was retrieved. The credibility of the project rides on this split plus good retrieval, and `evals/` measures both.

---

## 10. Setup & run

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # local model settings, no keys needed
ollama pull qwen3:14b-q4_K_M
# drop program PDFs into docs/, or use the fictional sample set:
python ingest.py                # builds chroma_store/ (python ingest.py --sample for the samples)
uvicorn app:app --reload        # serves the API and the page at http://127.0.0.1:8000
```

---

## 11. Known gotchas

- **Bad PDF extraction** wrecks retrieval. Scanned/image PDFs need OCR (`pytesseract`) — prefer text PDFs for the first set.
- **Chunk size** matters: too big = noisy retrieval, too small = lost context. Currently ~600 tokens with overlap, tuned by the evals.
- **Speed:** a 14B model doesn't fit an 8 GB GPU, so part of it runs on the CPU and an answer takes 2–6 minutes. Streaming hides some of it; most output time goes on programs the person clearly doesn't fit.
- **Retrieval quality beats model size.** If answers are wrong, the fix is almost always better chunks/retrieval, not a bigger LLM.
- **Don't claim legal/financial certainty.** It suggests eligibility and points to official sources; it doesn't guarantee entitlement. Say that in the UI.

---

## 12. Possible extensions (pick responsibly, not all)

- Local-language input and output (voice in, voice out).
- Click a citation to open the source PDF at that page.
- A per-program checklist showing each rule as met / not met / unknown.
- Document checklist export (PDF the person can carry to the office).
- Auto-ingest from official program portals on a schedule.
