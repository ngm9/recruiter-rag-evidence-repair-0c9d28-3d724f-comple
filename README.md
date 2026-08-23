## Task Overview

This project is a recruiting assistant that answers questions about candidates using resumes and interview guides stored in a pgvector-backed knowledge base. The current workflow can return confident answers from weak or incorrectly scoped evidence, which makes recruiter-facing summaries risky. Repeated source updates can also make retrieval quality worse over time, and sensitive contact details may appear in stored or returned content. Your work is to improve the RAG flow so candidate answers remain grounded, private, and operationally reliable.

## Objectives

- Keep repeated document updates from degrading retrieval quality.
- Return grounded answers when supporting candidate evidence exists.
- Avoid exposing sensitive source content in user-facing responses.
- Refuse answers when the knowledge base lacks reliable evidence.

## Helpful Tips

- Review how source text moves from documents into retrieved answer context.
- Analyze whether recruiter constraints survive every stage of retrieval.
- Consider how repeated updates affect stored evidence and ranking behavior.
- Think about what should happen when the best evidence is weak or unrelated.
- Explore how citations and public responses should reflect retrieved sources.

## How to Verify

> [!NOTE]
> Copy `.env.example` to `.env` and set your provider key. The invariant tests run offline and need no key; only the end-to-end run does.

Run the invariant suite:

```bash
pytest invariants/test_rag_behavior.py -q
```

Expected result:

```text
4 passed
```

The passing suite validates these required behaviors:

- Repeated ingestion is idempotent: ingesting the same sources twice keeps the chunk count stable instead of duplicating evidence.
- Stored chunk text is private: raw email addresses and phone numbers are redacted before chunks are written.
- Candidate scoping is enforced: retrieval with `candidate_id` returns only chunks for the requested candidate, and each returned chunk has a citation.
- Low-evidence questions refuse safely: unsupported questions return `{"answer": "Insufficient evidence", "citations": []}`.
- Public answers are private: generated response payloads redact contact details while preserving citation labels.

For an end-to-end generation check, set `OPENAI_API_KEY` in `.env`, ask a candidate-specific question, and confirm the answer cites only the retrieved evidence labels.
