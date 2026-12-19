# OpenRouter Alternatives Cheaper Than the 5.5% Credit Fee: What Each Gateway Actually Charges, the $25k BYOK Exemption, and the Cheapest Host per Model

Anyone comparing OpenRouter alternatives for cheaper token spending should start with how OpenRouter actually charges. It doesn't mark up the tokens themselves. The fee sits on every credit purchase: 5.5% on the Standard plan, 8% on Business, with a $0.80 minimum on card top-ups and 5% on crypto. So $1,000 of monthly usage costs $1,055, and $10,000 costs $10,550 to $10,800 depending on plan. Several alternatives charge less, and one option many heavy users miss is OpenRouter's own BYOK mode, free up to $25,000 of list-price usage per month.

> **Quick picks**
> - Want the fee gone outright: Vercel AI Gateway bills tokens at list with no platform fee (card processing may apply), and self-hosted LiteLLM charges nothing beyond your own server.
> - Spending thousands a month: stay on OpenRouter with your own provider keys. BYOK is free up to $25,000/month of list-price usage, then 5%.
> - Running open-weight models: the cheapest host differs per model. NanoGPT wins on DeepSeek and Qwen, Hugging Face on GLM and Kimi.
> - Want OpenRouter-style convenience with explicit per-model privacy levels (zero data retention, anonymous) and rates you can audit against list price: ppq.ai, a pay-per-token gateway with no subscription. 👉 [See ppq.ai's current model rates and pricing](https://ppq.ai/invite/febae3ed)

## ppq.ai's pricing, checked December 13, 2026

ppq.ai (PayPerQ) works in the OpenAI-compatible mold: fund a balance, send a model ID, pay per token. Its pricing page publishes a per-model rate table rather than subscription tiers, and as of the December 13 read we found no published plans and no published top-up fee, so confirm the checkout terms before funding.

The rates are easy to audit because they follow one pattern: every text-model rate checked works out to the model maker's list price plus 5.5%, built into the token price.

| Model | ppq.ai in / out per 1M tokens | Maker's list price |
| --- | --- | --- |
| Claude Sonnet 5.5 | $2.11 / $10.55 | $2.00 / $10.00 |
| Claude Haiku 5.5 | $0.1055 / $0.5275 | $0.10 / $0.50 |
| Claude Opus 5.5 | $4.22 / $21.10 | $4.00 / $20.00 |
| GPT-6.1 Terra | $1.055 / $5.275 | $1.00 / $5.00 |
| Gemini 3.8 Flash | $0.79 / $3.96 | $0.75 / $3.75 |
| GLM 5.3 | $1.477 / $4.642 | $1.40 / $4.40 |

Cached input is priced too: Claude Opus 5.5 lists at $0.211 per 1M cached tokens, GPT-6.1 Terra at $0.05275. If your app resends a long system prompt on every call, that column matters more than the headline rate.

On total cost this lands in roughly the same place as OpenRouter's floor, since OpenRouter also charges list for tokens plus 5.5% when you fund the balance. The differences are structural. Each model carries a `privacyLevel` of `anon`, `zdr` (zero data retention) or `e2e`, so you pick routes by data handling instead of by policy promise. A status page publishes hourly availability and time to first token measured on real PPQ traffic. Short aliases work without the provider prefix, an `auto` model picks per prompt (you pay the rate of whichever model answers), and there's an AutoClaw route for OpenClaw. The `/v1/models` endpoint lists current rates and needs no API key. Image, video and audio models are priced separately, per generation, minute or 1K characters, with distinct API and web-app rates.

Where it isn't cheaper: if your only goal is the lowest possible token rate, ppq.ai won't beat a list-price gateway, and OpenRouter sometimes routes through small hosts selling FP4/FP8 compressed builds below list. Its case is convenience with auditable rates and explicit privacy tiers, not a discount. 👉 [Check ppq.ai's model pricing and rates before your next top-up](https://ppq.ai/invite/febae3ed)

## What the 5.5% costs at your volume

| Monthly usage (list price) | OpenRouter Standard | OpenRouter Business | OpenRouter BYOK |
| --- | --- | --- | --- |
| $100 | $5.50 | $8.00 | $0 |
| $1,000 | $55.00 | $80.00 | $0 |
| $10,000 | $550.00 | $800.00 | $0 |

BYOK stays free until you pass $25,000 of list-price usage in a month, then 5% applies. If you already hold provider accounts with Anthropic, OpenAI or Google, this alone can erase the fee without switching anything.

The fine print worth knowing before you fund: credits may expire one year after purchase, they're refundable only within 24 hours, crypto purchases are never refundable, and failed requests aren't billed. One conflict across recent reads: the $0.80 card minimum and 5% crypto fee were still on the pricing page and FAQ in a December 8, 2026 read, but a mid-November read of the pricing page didn't show them. Check the FAQ the day you pay.

## What each gateway actually charges

Fees below were read from each vendor's own pricing pages between November 12 and December 8, 2026, and applied to $1,000 of monthly list-price usage.

| Gateway | Fee on top of list | $1,000/month costs | Note |
| --- | --- | --- | --- |
| OpenRouter Standard | 5.5% per credit purchase ($0.80 min; 5% crypto) | $1,055 | 8% on Business |
| Vercel AI Gateway | 0% on tokens; card processing may apply | $1,000 + processing | BYOK needs purchased credits; free tier has low rate limits |
| LiteLLM (self-hosted) | none, open source | $1,000 + your server | You hold every provider account yourself |
| Cloudflare AI Gateway | 0% with your own keys; 5% on Unified Billing credits | $1,000 or $1,050 | Analytics, caching and rate limiting are free |
| Requesty | list + 5% | $1,050 | EU data residency on every plan; free tier 200 requests/day on free models |
| Vynaris | 3% on the first $500/month, then 1% | $1,020 ($1,010 with a $500 upfront top-up) | Per-call cost receipts; figures self-published |
| Portkey | priced by logged requests, not tokens | plan-based | Free tier around 10k logs/month per a Nov 12 read; paid prices no longer published |
| CometAPI | 20% below official list, no surcharge | $800 by its own table | Self-published; prepaid credits don't expire |
| Kilo Gateway | list + 5% credit purchase fee | $1,050 | — |
| OpenCode Zen | list + 4.6% + $0.31 per top-up | $1,046 + | — |

Two caveats. First, the Vynaris, CometAPI, Kilo and OpenCode Zen figures come from those companies' own sites, not from an independent audit. Second, a cluster of smaller gateways publish "cheaper than OpenRouter" claims you should treat as vendor statements: one says 94 of its 126 listed chat models price under the maker's list and quotes Claude Sonnet 5.5 at $1.20/$3.00 against $2.00/$10.00; another says most of its chat models sit under list; a third claims the lowest price on the three models it checked. None of it is independently verified. The model makers keep official pricing pages for Anthropic and OpenAI, and checking a rate against those takes seconds before you move real volume.

## The cheapest route depends on which model you run

A late-November comparison of four popular open models (DeepSeek V4.1 Flash, Qwen3.8-27B, GLM-5.3, Kimi K3.1 Pro), with OpenRouter's 5.5% included, found no single winner:

- **DeepSeek V4.1 Flash and Qwen3.8-27B:** NanoGPT is cheapest, at $0.039/$0.40 and $0.15/$0.70 per million tokens respectively.
- **GLM-5.3 and Kimi K3.1 Pro:** Hugging Face Inference Providers is cheapest, because it reaches the same low-cost small hosts as OpenRouter without the credit fee. Kimi runs $0.24/$8.40 through one of those hosts.
- **Big hosts** (Together, Fireworks, Featherless, Synthetic) charge the official list: GLM at $1.40/$4.40, Kimi at $2.00/$10.00, up to five times the small-host rates.

Two rules that beat any single ranking. If your app writes more than it reads, rank by output price, where NanoGPT is lowest for DeepSeek, Qwen and GLM. And cheap small hosts can hit capacity at peak times, so keep a fallback: DeepInfra is the cheapest of the big hosts for all four models and prices cached DeepSeek input at $0.0042 per 1M tokens.

If you stay on OpenRouter for now, add `:floor` to the model name (for example `deepseek/deepseek-v4.1-flash:floor`). By default OpenRouter balances price against speed and uptime, so some requests land on pricier hosts; the suffix sorts by price instead. Once monthly spend passes a threshold, flat plans can undercut per-token billing entirely: NanoGPT PRO at $12/month includes 60M weekly input tokens, and Boost tiers run $4.99 with $9.99 of usage up to $44.99 with $99.99, cheaper on annual payment.

## Switching cost, and what actually happened in October 2026

Switching gateways is a base URL and an API key, since they all speak the OpenAI API format. The real switching cost is re-checking pricing terms, not rewriting code.

On October 2026: Railway disclosed that an attacker held access to parts of its internal systems from October 20 to 22 and was after AI provider API keys, with stored environment variables decrypted for some workspaces. Railway sent the possibly exposed keys to OpenRouter, Anthropic, OpenAI and others for revocation, which is why some OpenRouter users saw keys pulled. The breach was Railway's, not OpenRouter's. Separately, a forum post offered an "OpenRouter user database and API keys" for sale; OpenRouter's October 26 statement says its investigation found no evidence of unauthorized access to its data. Its Trustpilot score stood at 1.5/5 from 68 reviews that day, though review pages like that skew toward people with complaints. Its own status history showed multiple October degradations, including failed inference requests on October 26. Whichever gateway you pick, read its status page before your production traffic depends on it.

## Where that leaves you

- **Already hold provider keys and spend over $25,000/month at list:** OpenRouter BYOK, or Cloudflare/Vercel with your own keys. No percentage fee beats free.
- **Smaller spend, want zero platform fee:** Vercel AI Gateway if you already deploy there; self-hosted LiteLLM if you want the gateway inside your own network.
- **Running DeepSeek, Qwen, GLM or Kimi:** route per model. NanoGPT or Hugging Face for the cheapest rates, DeepInfra as the reliable fallback, and `:floor` on OpenRouter in the meantime.
- **Want one prepaid balance, rates you can check against list price, and explicit zero-data-retention or anonymous privacy levels per model:** that's ppq.ai's pitch, at list plus 5.5% per token. 👉 [See ppq.ai's current rates and model pricing](https://ppq.ai/invite/febae3ed)

Before funding anywhere, confirm four things on the live pricing and FAQ pages: today's top-up fee and minimum, whether credits expire, the refund window, and the current rate for your specific model. Gateway pricing changed at least once this quarter, so the page you read the day you pay is the only one that counts.
