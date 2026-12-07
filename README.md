# Unclaimed

Describe your situation, get the benefit programs you likely qualify for, what each pays, and the documents you need. Every answer is drawn only from the program documents in `docs/` and cites them.

## Results

Every change is scored by code against fixed test people (each with programs they must get and programs they must not), and every version's results are kept in `evals/results/`, including the ones that made things worse and were reverted.

| Eval set | Cases | Passed |
|---|---|---|
| Fictional programs, [evals/cases.jsonl](evals/cases.jsonl) | 25 | 24 (baseline 17) |
| Real official program documents | 14 | 10 |
| Held-out: cases written before any run, on documents never used while tuning | 11 | 11 |

The real and held-out documents are kept out of git, so only the fictional set can be re-run from a clone.

**Speed:** median 150–200 s per question with `qwen3:14b` on an 8 GB laptop GPU, because the model doesn't fit in VRAM and about 40% of it runs on the CPU. Answers stream, so each program appears as soon as it's checked.

## How it avoids made-up answers

- The model never says who qualifies. It answers yes / no / unknown for each rule in the retrieved text, and `eligibility()` in code gives the verdict.
- A citation counts only if that exact file and page was retrieved. Program names are matched to retrieved programs, so an invented program is dropped.
- If nothing relevant is retrieved, the model isn't called at all.

Plan and design notes: [PLAN.md](PLAN.md).

## Try it

```bash
python ingest.py --sample      # loads the 12 fictional programs, no PDFs needed
```

Then follow Setup and Run below (skip `python ingest.py`), and try "24 year old rideshare driver, married, one kid aged 3".

## Setup

```bash
python -m venv venv
venv\Scripts\activate          # Windows; macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env         # macOS/Linux: cp
ollama pull qwen3:14b-q4_K_M   # free local model; any Ollama model works via MODEL_NAME
```

Everything runs on your machine. No API keys, no paid services.

## Run

```bash
python ingest.py               # reads docs/*.pdf, rebuilds chroma_store/ (or --sample)
uvicorn app:app --reload       # open http://127.0.0.1:8000
```

`GET /health` returns the chunk count, so you can confirm ingest ran. `POST /ask` takes `{"question": "...", "history": [], "region": null}`; `POST /ask/stream` takes the same and streams one JSON event per line.

Set each PDF's program name and region in `docs/meta.json` (see `docs/README.txt`). When the documents cover more than one region, the page shows a "Where you live" picker (`GET /regions`) and answers only from that region's programs. Your PDFs, `meta.json` and any `docs/*.jsonl` stay out of git.

## Test

```bash
pytest
```

The tests check chunking, retrieval and the eval grader. They never call the LLM.

## Eval

```bash
python evals/run_eval.py                  # 25 test people against 12 fictional programs, graded by code
python evals/run_eval.py --variant v1     # after a change; compare variants in the report
python evals/run_eval.py --real           # your own docs/*.pdf + docs/real_cases.jsonl (same case format, plus "region")
python evals/run_eval.py --heldout        # docs/heldout/: cases written before the first run
python evals/run_eval.py --cases c01,c11  # a quick subset
```

The cases are in [evals/REVIEW.md](evals/REVIEW.md). Results go to `evals/results/`. A case passes only if it finds every expected program, lists nothing wrong or invented, has every citation verified, and asks for missing facts when the person is vague.

## Swap points

- `rag/embed.py` `embed()`: embedding model (currently all-MiniLM-L6-v2 via Chroma's ONNX build)
- `rag/generate.py` `generate()`: LLM provider (currently local Ollama, model from `MODEL_NAME`)
- `rag/loader.py` `load_documents()`: document source
- `store.MAX_DISTANCE`: how close a chunk must be to count as relevant; tune it once real documents are loaded

Results suggest eligibility only. They don't guarantee anyone gets the benefit.
