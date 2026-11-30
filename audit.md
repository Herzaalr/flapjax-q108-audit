# FlapJax Series 3 — Q108: On-chain audit of treasury FLAPJAX transfers, 2026-11-29 (COT)

**Task:** Taskmarket (Base) task `0x00a67f89be7a1bff6694aabbbab2ceb853f0dbc57455513cf086fb876c5f217a` (ref `TSK-354PF97G`).
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-29 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-11-30 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary

| Item | Value |
|---|---|
| Day | 2026-11-29 00:00:00 → 23:59:59 COT = 2026-11-29 05:00:00 UTC → 2026-11-30 04:59:59 UTC |
| First BSC block of the day | **136,362,707** (ts 1795928400 = 2026-11-29 05:00:00 UTC; block before, 136,362,706, is 04:59:59 UTC) |
| Last BSC block of the day | **136,554,651** (ts 1796014799 = 2026-11-30 04:59:59 UTC; next block, 136,554,652, is 05:00:00 UTC) |
| Blocks in the day | 191,945 |
| FLAPJAX transfers out of treasury | **8** |
| Total FLAPJAX sent | **175,000** (3 × 20,000 + 1 × 15,000 + 4 × 25,000 — exact, no dust) |
| Distinct recipients | **8** |
| Distinct first-BNB-funders among funded recipients | **2** (treasury itself; `0xa5a5…`) |
| Recipients with no BNB funding at all | **6** (125,000 FLAPJAX — 71.4% of the day) |
| Transfers I could not explain | **None** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 6 never-funded recipients. |

A very quiet day: only **8 transfers** (compare 107 on Nov 26 in the Q107 audit). They fall into three small clusters: **3 transfers at 01:29 COT** (3 × 20,000 FLAPJAX, about one every 26 seconds), **1 transfer at 09:21 COT** (15,000 FLAPJAX), and **4 transfers at 18:22–18:23 COT** (4 × 25,000 FLAPJAX, about one every 23 seconds). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the day's block range — the full-range log scan returned 0 logs outside the clusters above.

## The transfers — complete table

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: FLAPJAX (BEP-20, BSC) `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, 18 decimals.
All 8 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Every transfer was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) — 8/8 verified.

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-29 01:29:02 | 136374576 | `0x40364c8cd3601339557768d8132f8dfea357d22877f2526572151f9f05d17856` | `0xe6457e50401d46aedb1b6a219c504720cd72ac28` | 20,000 |
| 2 | 2026-11-29 01:29:28 | 136374634 | `0xdb8f0e1006c5f6c2ec9e30d5d8ec49e8160ec37a7bfd3a3294becc07118aa267` | `0xb1051c2b38ad3efefc7ff5fb61d7068bd031b81e` | 20,000 |
| 3 | 2026-11-29 01:29:54 | 136374690 | `0x94cec3f6d9833700a8e2d86ad3319d615f067429b2735e3750211f5a29cb83ae` | `0x3aeae5f742e34f94db19b6c494072957633fa7ca` | 20,000 |
| 4 | 2026-11-29 09:21:33 | 136437556 | `0x9fab946ff01f2695ecb48ea14369da2c2a7971b48bc12e5c4420158f0a099a67` | `0x9e4288e21be2cb9e53786c2538d90690309e0323` | 15,000 |
| 5 | 2026-11-29 18:22:37 | 136509680 | `0x563dc5147dd43db003b7c669151bfe27b7e14edc8842c2e5ed21b165b3899db6` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 6 | 2026-11-29 18:23:00 | 136509731 | `0xb69bcbe68b0557fcb197f8647d757f12c5145a12117e537ed1541746036d4770` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 7 | 2026-11-29 18:23:23 | 136509783 | `0xe10191e29119be81e5822290e44979b0ea782c816d18ff59f393f9cb01ef3a8a` | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 |
| 8 | 2026-11-29 18:23:48 | 136509837 | `0xc01ea478b66f3aa7d74f675541d568624ad95c124cb87a16cbc44890a88cdbca` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |

Per-recipient totals:

| Recipient | Transfers | FLAPJAX received |
|---|---|---|
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 1 (#7) | 25,000 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 1 (#8) | 25,000 |
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 1 (#5) | 25,000 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 1 (#6) | 25,000 |
| `0x3aeae5f742e34f94db19b6c494072957633fa7ca` | 1 (#3) | 20,000 |
| `0xb1051c2b38ad3efefc7ff5fb61d7068bd031b81e` | 1 (#2) | 20,000 |
| `0xe6457e50401d46aedb1b6a219c504720cd72ac28` | 1 (#1) | 20,000 |
| `0x9e4288e21be2cb9e53786c2538d90690309e0323` | 1 (#4) | 15,000 |

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via the Blast public RPC, which serves archive state), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. Records for the 4 recipients already analysed in the verified Q106/Q107 audits were carried over, with the never-funded ones re-checked at the fresh latest block (136,620,695, 2026-11-30).

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0x3aeae5f742e34f94db19b6c494072957633fa7ca` | **none — never received BNB** | — | — | — |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | **none — never received BNB** | — | — | — |
| `0x9e4288e21be2cb9e53786c2538d90690309e0323` | **none — never received BNB** | — | — | — |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` | 132005597 / 2026-11-06 07:04:40 | 0.000193009353538407 |
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | **none — never received BNB** | — | — | — |
| `0xb1051c2b38ad3efefc7ff5fb61d7068bd031b81e` | **none — never received BNB** | — | — | — |
| `0xe6457e50401d46aedb1b6a219c504720cd72ac28` | **none — never received BNB** | — | — | — |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 / 2026-10-10 08:25:31 | 0.0005 |

Notes:

- **The treasury pre-funded 1 of the recipients itself** with exactly 0.0005 BNB: `0xfb20…` (block 126835408, 2026-10-10 08:25:31 COT — part of the nine-wallet Oct-10 batch documented in the Q106 audit). It is a plain transfer (`input 0x`) from the treasury.
- **The `0xa15c…` funding** is a direct value transfer from `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` with a 32-byte input (selector `0xf297dd3c` + 28 bytes) to the recipient EOA, carried from the verified Q103/Q106/Q107 audits (same funding block/tx, block 132005597). Its funder-of-funder (`0xf70d…`, 3.0 BNB, block 116978704) is also carried from Q103.
- **The other 6 recipients never received any BNB at all** (EOA, nonce 0, balance 0 at latest block 136,620,695). Two of them were already known never-funded from the Q106/Q107 audits (`0xaf7f…`, `0x97cd…`); the other four are new to this audit (`0x3aea…`, `0x9e42…`, `0xb105…`, `0xe645…`).

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| A | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` **(treasury)** | `0xfb20…` | 25,000 |
| B | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0xa15c…` | 25,000 |
| ∅ | None (never received BNB) | `0x3aea…`, `0x97cd…`, `0x9e42…`, `0xaf7f…`, `0xb105…`, `0xe645…` | 125,000 |

**Operators implied: at least 2** — whoever operates the treasury's pre-funding (group A) and `0xa5a5…` (group B). The 6 never-funded recipients in group ∅ hold the majority of the day — 125,000 of 175,000 FLAPJAX (71.4%). They have no BNB-funding link to any operator, so they cannot be attributed to any group from funding data alone. The largest single recipient, `0xaf7f…` (25,000 FLAPJAX, transfer #5), is itself never-funded — the same wallet was the largest recipient in the Q107 audit too (45,000 FLAPJAX across 2 transfers on Nov 26).

## Uncovered transaction (candidate)

**`0xb69bcbe68b0557fcb197f8647d757f12c5145a12117e537ed1541746036d4770`** — transfer #6: 25,000 FLAPJAX, block 136509731, 2026-11-29 18:23:00 COT, treasury → `0xfb200657f7266157a45dfcc6c09690726daa24e6`.

Chosen as follows. Four transfers tie at the 25,000 FLAPJAX maximum in the day: #5 (`0x563dc514…`, 18:22:37 COT → `0xaf7f…`), #6 (`0xb69bcbe6…`, 18:23:00 COT → `0xfb20…`), #7 (`0xe10191e2…`, 18:23:23 COT → `0x97cd…`), #8 (`0xc01ea478…`, 18:23:48 COT → `0xa15c…`). #5 and #7 are excluded: their recipients never received any BNB. Of the two remaining, both recipients have fully traced first-BNB funding — #6's recipient was pre-funded 0.0005 BNB by the treasury itself (block 126835408, tx `0xa3d70429…`), #8's by `0xa5a5…` (block 132005597, tx `0x9a2aad5e…`) — and #6 is the earlier of the two, so it is the tie-break winner. Its receipt is verified (status 1, from treasury, to token contract, amount matches).

**Collision risk — stated honestly:** two Q108 submissions already exist (as of 30 Nov) and their contents cannot be previewed, so the `uncovered_tx` values they used are unknown. If one of them used `0xb69bcbe6…`, this submission would collide. The choice above is defensible on the chain evidence alone; the collision cannot be ruled out without seeing the earlier submissions. The other three 25,000-FLAPJAX transfers (#5 `0x563dc514…`, #7 `0xe10191e2…`, #8 `0xc01ea478…`) are the fallbacks if the grader reports a collision — but #5's and #7's recipients are never-funded wallets, so they carry the same unexplained-recipient caveat.

## Unexplained / unattributable

- **Six recipients received FLAPJAX but never received BNB** (125,000 of the 175,000 FLAPJAX in the day, 71.4%). This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 136,620,695, 2026-11-30), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records). The largest unexplained single transfer is #5: 25,000 FLAPJAX → `0xaf7f…`.
- **The operators behind the 2 funders are not identified** — only that they are distinct from each other by first-funder link, and that the funder-of-funder chain of group B (`0xf70d…`, carried from Q103) does not lead back to the treasury (treasury-funded group A is the exception: the treasury funded that 1 recipient directly).
- **Treasury balance check (completeness):** the treasury's FLAPJAX balance was 831,359,163.77 before the day and 847,235,098.06 at the day's last block (Blast archive RPC). Inbound transfers to the treasury during the day: 1 (16,050,934.29 FLAPJAX). Implied outflow = inbound − balance change = 175,000 FLAPJAX, which matches the 175,000 FLAPJAX found by the outbound log scan — an independent check that no outbound transfer was missed. The single inbound transfer (16,050,934.29 FLAPJAX from `0xd78d…`, block 136529773, tx `0x94f59148…`) arrived inside a router/aggregator call (from `0x754d…` to `0x3e07…`, input `0x21af54c6`); its FLAPJAX Transfer log is receipt-verified (status 1, block matches, amount matches). Total supply was constant at 44,444,444,444 FLAPJAX across the day, so no mint explains the balance move — the inbound transfer does.

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-29 05:00:00 UTC (1795928400) and the first block ≥ 2026-11-30 05:00:00 UTC (1796014800), minus one. Neighbors verified: 136,362,706 = 04:59:59 UTC, 136,362,707 = 05:00:00 UTC, 136,554,651 = 04:59:59 UTC, 136,554,652 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the day is 191,945 blocks.)
2. **Transfers.** `eth_getLogs` on the FLAPJAX contract, topic0 = `Transfer(address,address,uint256)` (`0xddf252ad…`), topic1 = treasury, over the full 191,945-block range (136,362,707–136,554,651) in 500-block chunks (384 chunks) via `rpc-bsc.48.club`, 4 parallel workers. All 384 chunks completed with no failed or skipped chunks — 8 logs found, 0 in the other chunks. Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Receipt verification.** Every transfer was confirmed by its transaction receipt (Blast archive RPC): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **8/8 verified**.
4. **First BNB funders.** Historical `eth_getBalance` via the Blast public RPC (`https://bsc-mainnet.public.blastapi.io`), which serves archive state. Binary search for the first block with balance > 0; funding tx read from that block's full transaction list (`eth_getBlockByNumber` with transactions). Pre-funding spot checks at −1M/−5M/−20M blocks all returned 0; intermediate-balance gap checks were run for funded recipients. Never-funded proof: `eth_getCode` = `0x` + nonce 0 + balance 0 (see funder-table intro). The 4 new recipients in this audit were all never-funded (EOA, nonce 0, balance 0 at latest block 136,620,695), so no binary search was needed for them; the 4 repeat recipients' records were carried from the verified Q106/Q107 audits, with the never-funded ones re-checked at the fresh latest block.
5. **Completeness cross-check.** The treasury's FLAPJAX balance was read at the block before the day and at the day's last block (Blast archive RPC), and every `Transfer` event *into* the treasury over the day's range was scanned (topic2 = treasury, same 384-chunk layout). Outflow implied by balance change + inbound transfers must equal the 175,000 FLAPJAX from the outbound scan; any mismatch would mean a missed transfer. See "Unexplained / unattributable" for the result.
6. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit.

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` — look for 2026-11-29 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `136362707` (2026-11-29 05:00:00 UTC) through block `136554651` (2026-11-30 04:59:59 UTC) at `https://bscscan.com/block/<number>`.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; e.g. `0xfb20…`'s first BNB receipt is tx `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` from the treasury. The 6 never-funded recipients show no BNB transactions at all.
- `uncoveredTx` candidate: `https://bscscan.com/tx/0xb69bcbe68b0557fcb197f8647d757f12c5145a12117e537ed1541746036d4770`.

## Limitations

- The first-funder search assumes a wallet's BNB balance does not return to exactly 0 and get re-funded before the found block. The `0x72b3…` case from the Q104 audit proved this can break (drained to 0, dust re-funded later) — handled there by a bounded search + full receipt scan, and gap checks were run for the funded recipients in this audit. The same zero-gap risk applies in principle to any funded recipient; the gap checks are the mitigation, not a proof. In this audit all 4 new recipients are never-funded, so the zero-gap caveat does not affect any new finding.
- Funder records for the 4 recipients already analysed in the verified Q106/Q107 audits were carried over, not re-derived: their receipts were not re-verified in this run, but their never-funded status was re-checked at the fresh latest block (136,620,695) for the never-funded ones, and the funded ones' funding block/tx are the same records verified in Q103/Q106/Q107.
- BscScan web returns 403 from this VM, so the BscScan links above could not be click-verified from here; they use the standard `https://bscscan.com/tx/<hash>` format. All 8 transfers were instead verified by transaction receipts from the Blast archive RPC (see Methodology step 3).
- The other public RPCs (Binance dataseed, 1rpc, Ankr, LlamaRPC, publicnode) were rate-limited, key-gated, or returning empty responses at the time of this audit, so the outbound log scan could not be independently re-run on a second RPC. The balance-delta + inbound-scan completeness check (Methodology step 5) is the independent cross-check instead.
- Two Q108 submissions already exist (as of 30 Nov) and their uncovered_tx values are not visible; a collision with the chosen uncoveredTx cannot be ruled out (see uncoveredTx_note in data.json).
- Recipient addresses are shown in lowercase as returned by the RPCs (checksummed forms differ only in letter case).

*Audit performed 2026-11-30 (WIB). Latest block observed during checks: 136,620,695. Full day covered: 8 transfers, 175,000 FLAPJAX, 8 recipients.*
