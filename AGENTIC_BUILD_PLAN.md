# Policy Pal build plan

## Outcome

Build a question-answering service over synthetic company policies. Show the route taken, an answer supported by page-level evidence, or an explicit insufficient-evidence result. Keep the existing Excel summarizer runnable.

## Baseline

Read `scripts/pdf_summarization_deepseek2.py`. It uses PyMuPDF, joins pages, submits the first 10,000 characters to OpenRouter, parses headings with regex, and writes a workbook. Reuse page extraction through a new ingestion module. Keep the batch entry point independent of the query service.

## Build order

1. **Week 1 — Ingestion and benchmarks.** Add `policy_pal/ingest.py`, `scripts/ingest.py`, and `evals/questions.jsonl`. Use 10–20 synthetic policy PDFs. Preserve document ID, title, version, physical PDF page, chunk ID, and source location. Start at 500 tokens with 50-token overlap within pages. Record document hashes and replace stale chunks when a document changes. Label 20 questions before tuning, with expected answers and required evidence pages. Include direct lookup, cross-document synthesis, version conflicts, and no-answer cases.
2. **Week 2 — Retrieval baselines.** Add `policy_pal/retrieval.py` with BM25, a local Qdrant dense index, and rank fusion. Report page-level Hit@5 and all-required-pages coverage. Compare keyword, dense, hybrid, and hybrid plus reranking using the same questions. Keep reranking if the gain justifies latency and cost.
3. **Week 3 — Graph and citations.** Add `policy_pal/graph.py`. Route direct lookups to keyword search with hybrid fallback for weak results. Route synthesis to up to three rewrites with fused retrieval. Generate structured citations using retrieved chunk IDs and validate them server-side. Return `insufficient_evidence` when evidence is missing. Evaluate citation support separately from citation ID validity. Compare routed retrieval against always-hybrid.
4. **Week 4 — API and demo.** Add `policy_pal/api.py` with `POST /query` and `GET /health`. Return status, answer, page-linked citations with excerpts, and route. Record latency, token usage, and estimated cost. Package the public corpus and index setup in a hosted demo. Document architecture, reproducible setup, and observed eval results.

## First ticket

Implement only page-aware ingestion and the evaluation data. Re-ingesting unchanged PDFs should preserve chunk identities and counts. A reviewer should be able to open the exact evidence page for each answerable question. Defer the API and graph until this baseline is reproducible.

## Demo

Ask whether a manager can approve a contractor’s travel expense above $500. Show evidence from the contractor policy and the approval matrix, followed by a question outside the corpus.
