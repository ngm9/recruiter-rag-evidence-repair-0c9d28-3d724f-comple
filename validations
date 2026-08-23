## Validations

Changes made:

- Added `pytest.ini` so invariant tests can import the local `app` package.
- Made OpenAI an optional runtime import for offline test paths.
- Redacted email addresses and phone numbers from stored chunks and public payloads.
- Deleted existing chunks before re-inserting chunks for an updated source document.
- Applied retrieval filters such as `candidate_id` before ranking evidence.
- Refused low-similarity evidence with `{"answer": "Insufficient evidence", "citations": []}`.

Test command:

```bash
pytest invariants/test_rag_behavior.py -q
```

Result: `4 passed`

![Passing tests](passing-tests.png)
