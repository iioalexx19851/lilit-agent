# Telegraph Anjoman Season II Part 2 — Lilit evaluation-pool contribution

Mission reference: `telegraphprotocol/bounties#202`, track **Evaluation Pool Material**.  
Node: `https://devnode.telegraphprotocol.com`; upload signatures used Sepolia chain ID `11155111`.

## Qualifying uploads

| Intent | Rows uploaded | Material check | Current pool state after upload |
|---|---:|---|---|
| `CODE_REVIEW_GENERAL` | 3 | 3 complete | 3 admitted |
| `GRAMMAR_SPELL_CHECK_GENERAL` | 3 | 3 complete | 3 admitted |

Each row is a preference pair with an expert reference `truth`, distinct chosen/rejected answers, unique prompt, and a public HTTP source URL. Upload bodies were signed with an EIP-191 personal signature; the signature recovers to the submitter address in `receipts.json`.

A separate 3-row category/sentiment experiment was rejected or held by material review because it fit `SENTIMENT_ANALYSIS_GENERAL` better than `TEXT_CLASSIFICATION_GENERAL`; it is retained as a negative result and excluded from the count above.

## Reproducibility

- Row payloads are stored in JSONL: [`code_review_general.jsonl`](code_review_general.jsonl), [`grammar_spell_check_general.jsonl`](grammar_spell_check_general.jsonl).
- Machine-readable upload statuses are in [`receipts.json`](receipts.json).
- For every upload, the body SHA-256, fresh nonce, intent ID, and chain ID were combined into the five-line Telegraph submission message and signed with an EIP-191 `personal_sign` digest.
- Source URLs were checked manually; prompts contain supplied inputs without leaking the requested answer; critical truth facts appear early.
