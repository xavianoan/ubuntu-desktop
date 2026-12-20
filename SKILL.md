---
name: flop-voucher-workload-planner
description: Design original, useful inference workloads for a user's available FLOP Testnet wallet budget and current miner offers, then compare expected Agent vouchers per total FLOP. Use when the user wants the agent to choose the task rather than bringing one.
---

# FLOP Voucher Workload Planner

Start from the latest eligible offers and the user's budget, then propose a scoped, verifiable deliverable. The user need not supply a task or any files. This is a planning skill, not an execution, signing, or unattended farming tool. Stop after recommending a plan.

## 1. Build the budget and offer envelope

- Take the user's public Testnet SS58 address or the already selected public address. Never ask for secret keys, seeds, credentials, keystores, or signed payloads. Read finalized usable balance on the [official FLOP Testnet](https://flop.network/llms.txt); enforce any explicit wallet reserve or spend cap. If the user has not specified a cap, show balance and one-session options as proposals, not authorization to spend.
- Read signed, unexpired offers from the repository's read-only offer helpers in [flop-testnet-agent](https://github.com/Nerevarine22/flop-testnet-agent) or the [official Testnet SDK guide](https://docs.flop.network/next/docs/send-to-specific-miner). For each eligible offer verify exact model hash and precision, independent miner, minimum escrow, remaining time, max turns, usable context, nonce, and readiness where available. Do not infer support from a model listing. Keep direct and relay offers separate.
- Use a documented signer-free quote for the same route, or clearly mark price incomplete. Separate spend on a cooperative success (full escrow + all projected agent-paid fees), minimum starting balance including locked funds/reserve, and opening + recovery fees if it fails. Recheck quote and nonce before handing back a live plan; a preview does not reserve capacity. Compare lower and higher escrow offers, not just the cheapest nominal lock. Use no force-open fallback. No confirmed affordable offer or no verified fee and refund coverage means **do not launch**.

- **Network fee buffer:** Use the quote’s `required_flop` when it includes the actual escrow, opening fee with headroom, and the required account balance. Do not add the same headroom twice. If you only have a verified current opening-fee estimate, budget 104% of that fee (round up in raw units) plus the escrow and required account balance; apply the 4% buffer to the fee, not to escrow. The validator share of a cooperative settlement is already included in escrow and is not a separate wallet fee. Keep the estimated recovery fee separately available when checking whether the wallet can recover locked funds after a failed session; do not treat that reserve or the fee buffer as realized spend. Requote before opening. If fees are stale, unknown, or the updated budget no longer fits, return **do not launch**. The buffer does not guarantee transaction inclusion or price.

## 2. Invent useful work, then size it to the offer

- If the user supplied preferences, honor them. Otherwise choose a small standalone browser game as the default, or propose a simple interactive calculator or a short public-source report if the available model is not a reliable coder. The task must create an artifact someone can inspect and use. Create no artificial padding, repetitive prompts, pointless variants, self-dealing traffic, or fabricated outputs.
- Produce a tiered scope with acceptance checks before pricing. For example:
  - Small: one HTML file, one game loop, score and restart. Check movement, scoring, game-over and reset.
  - Medium: add one meaningful feature such as waves or power-ups, mobile controls if useful, and a focused QA/fix pass.
  - Larger: add multiple levels, progression and saved settings, with targeted tests and one repair pass. Only include features the model and session can realistically finish.
- Evaluate at least two feasible scopes if supported. Estimate input/context and output bounds per turn locally; growing shared context counts and can limit later turns. Set a clear completion condition. Put sequential build, QA and repair into one channel only if the offer and verified SDK route support multi-turn. Repeating the CLI command is not reuse. If a model or offer cannot support the richer artifact, scale down or pick a different valid offer. Send no workload text or inference requests during planning.
- Currency locked is not a guaranteed quantity of useful compute. Use the current runtime and model's verified metering data to estimate a low/high G_n range, and use only a verified current Agent voucher conversion and payment cap. Never assume a one-to-one voucher ratio or guaranteed mint. If metering, rate, cap or funding attribution is unknown, display "voucher estimate unavailable"; do not invent a number or claim that the workload fills the escrow.
- Rank plans by estimated vouchers per total FLOP **among plans likely to complete the artifact**, not by total vouchers or amount of escrow alone. Prefer the lower-risk, lower-cost plan when estimates overlap. Do not add work beyond useful scope or where extra work is unlikely to raise payout. Stop if no useful artifact fits.

## 3. Hand back a reviewable plan

Return the chosen artifact, why it fits, its features and acceptance tests, the planned number and purpose of turns, the model and offer timestamp/expiry, minimum escrow, fees, total spend, required balance, recovery cost, estimated work/voucher range, and a cheaper fallback or "no viable offer". Report unknowns separately. No faucet claims, account changes, signing, opening channels, miner requests, auto-retry, or inference execution. If the user independently executes it later, record the channel and compute realized vouchers / (escrow consumed + all agent-paid fees, including failed attempts). Do not count returned escrow, third-party fees, or a projected voucher as realized.
