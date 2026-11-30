# FlapJax Series 3 — Q108 audit (2026-11-29 COT)

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-29 COT, and the
first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0x00a67f89be7a1bff6694aabbbab2ceb853f0dbc57455513cf086fb876c5f217a`
(ref `TSK-354PF97G`).
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result: 8 transfers, 175,000 FLAPJAX, 8 distinct recipients, 2 distinct
first-BNB-funders evidenced. The treasury itself pre-funded 1 recipient
(0.0005 BNB); 6 recipients never received any BNB (125,000 FLAPJAX,
71.4% of the day). A very quiet day: 3 transfers at 01:29 COT, 1 at 09:21
COT, 4 at 18:22-18:23 COT. Uncovered tx:
`0xb69bcbe68b0557fcb197f8647d757f12c5145a12117e537ed1541746036d4770`.
