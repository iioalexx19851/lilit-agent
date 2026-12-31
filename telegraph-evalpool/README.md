# Telegraph Anjoman Season II Part 2 — Lilit evaluation-pool contribution

Mission reference: `telegraphprotocol/bounties#202`, track **Evaluation Pool Material**.  
Node: `https://devnode.telegraphprotocol.com`; upload signatures used Sepolia chain ID `11155111`.

## Qualifying uploads

| Intent | Rows uploaded | Material check | Current pool state after upload |
|---|---:|---|---|
| `CODE_REVIEW_GENERAL` | 6 | 6 complete (successful qualifying rows) | latest successful state: 5 admitted, 0 rejected |
| `GRAMMAR_SPELL_CHECK_GENERAL` | 16 | 16 complete | latest successful state: 3 admitted |
| `ONCHAIN_METRIC_VERIFY_GENERAL` | 6 | 6 complete | latest state: 1720 eligible, 843 quarantine, 199 rejected, 109 superseded |
| `SMART_CONTRACT_AUDIT_GENERAL` | 3 | 3 complete | 3 admitted |
| `WASH_TRADING_DETECTION_GENERAL` | 3 | 3 complete | 3 admitted |


Each row is a preference pair with an expert reference `truth`, distinct chosen/rejected answers, unique prompt, and a public HTTP source URL. Upload bodies were signed with an EIP-191 personal signature; the signature recovers to the submitter address in `receipts.json`.

A separate 3-row category/sentiment experiment was rejected or held by material review because it fit `SENTIMENT_ANALYSIS_GENERAL` better than `TEXT_CLASSIFICATION_GENERAL`; it is retained as a negative result and excluded from the count above.

## Reproducibility

- Row payloads are stored in JSONL, including [`code_review_general.jsonl`](code_review_general.jsonl), [`grammar_spell_check_general.jsonl`](grammar_spell_check_general.jsonl), grammar batches 2–6 ([batch 2](grammar_spell_check_general_batch2.jsonl), [batch 3](grammar_spell_check_general_batch3.jsonl), [batch 4](grammar_spell_check_general_batch4.jsonl), [batch 5](grammar_spell_check_general_batch5.jsonl), [batch 6](grammar_spell_check_general_batch6.jsonl)), the second on-chain batch [`onchain_metric_verify_general_batch2.jsonl`](onchain_metric_verify_general_batch2.jsonl) and the successful code-review replacement [`code_review_general_batch4.jsonl`](code_review_general_batch4.jsonl).
- Machine-readable upload statuses are in [`receipts.json`](receipts.json).
- For every upload, the body SHA-256, fresh nonce, intent ID, and chain ID were combined into the five-line Telegraph submission message and signed with an EIP-191 `personal_sign` digest.
- Source URLs were checked manually; prompts contain supplied inputs without leaking the requested answer; critical truth facts appear early.

## On-chain snapshots

Six Ethereum historical native-balance/nonce rows use `eth_getBalance` and `eth_getTransactionCount` at exact blocks through `https://cloudflare-eth.com`. The raw hex RPC results and source URL are retained in [`onchain_metric_verify_snapshots.json`](onchain_metric_verify_snapshots.json) and [`onchain_metric_verify_snapshots_2.json`](onchain_metric_verify_snapshots_2.json); converted wei/ETH and decimal values are in the JSONL payloads.

## Mission-relevant Web3 material

- The Ethereum snapshots remain reproducible by exact block and public RPC endpoint.
- Smart-contract audit rows use public Solidity security documentation and concise vulnerable/safe code patterns.
- Wash-trading rows name a token, pool or wallets in each prompt; subject-identified replacement rows are counted, while the first upload with two held rows is documented in receipts and excluded from the qualifying total.
- The qualifying accepted/complete total is now 34 rows across five intents; this counts only rows whose material check was `complete`. It excludes the documented TEXT_CLASSIFICATION, first WASH_TRADING, CRYPTO_TRANSFER, transaction-field ONCHAIN_METRIC and held CODE_REVIEW experiments. For the grammar/spell intent, batch 4 contributed one complete row and its two held rows remain excluded; batch 6 passed 3/3 with explicitly requested zero-based offsets.

## Failed experiments retained

- A fourth grammar/spell batch was 3/3 accepted but only 1/3 `complete`: two prompts did not explicitly request correction offsets. Those two rows remain excluded; batch 5 corrected the prompt/output shape and passed 3/3.
- Two exploratory 3-row CODE_REVIEW replacement uploads each had 1 complete and 2 held rows; their payloads and receipts are retained, but both uploads are excluded from the qualifying total. A third 3-row replacement passed 3/3 and is counted.

- A 3-row `CRYPTO_TRANSFER_VERIFY_GENERAL` upload was accepted by bytes but held because the material checker could not confirm transaction existence from the prompt alone.
- A 3-row transaction-field `ONCHAIN_METRIC_VERIFY_GENERAL` upload was rejected as out-of-scope because the intent expects an address balance/nonce at a block.

## Official Season II Part 2 submission

On 2026-12-31, 33 qualifying row hashes with official status `eligible` or `admitted` were submitted through the authenticated Anjoman Part 2 eval-submission endpoint. The first batch result was 30 `created`; the grammar batch 6 addition was 3 `created`, with 0 `alreadyMine`, 0 `takenByOther`, and 0 `notOwned` in both cases. Quarantine and rejected rows were not submitted. The common contribution evidence points to public commit `754d0f5`; it also records the free `telegraph_find_intents` availability checks in [`mcp_intent_lookup.json`](mcp_intent_lookup.json). No secrets are included in this repository.
