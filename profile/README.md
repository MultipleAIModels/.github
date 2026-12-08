<div align="center">

# Multimodels

**Every top AI model — plus uncensored ones — behind one API key.**

One OpenAI- and Anthropic-compatible endpoint for GPT, Claude, Gemini, Grok,
DeepSeek, GLM and Kimi — including abliterated models that don't refuse.

[![Website](https://img.shields.io/badge/Website-ablitmodels.com-10a37f.svg)](https://ablitmodels.com)
[![Docs](https://img.shields.io/badge/Docs-ablitmodels.com%2Fdocs-4b5563.svg)](https://ablitmodels.com/docs)
[![API](https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic%20compatible-blue.svg)](https://ablitmodels.com/docs)

</div>

---

## What is ablitmodels?

ablitmodels is a single API gateway to the world's leading AI models. Point the
OpenAI or Anthropic SDK you already use at ablitmodels, keep your code, and reach
every model with **one key** — billed per token, no subscription.

- **One key, every provider** — GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi.
- **Drop-in compatible** — change the base URL and key; keep the rest of your code.
- **Uncensored & abliterated models** — open models with the refusals removed.
- **Pay per token** — new keys include free trial credit; failed requests aren't charged.
- **Streaming, tool calling, long context** — the full feature set.

```js
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.ABLITMODELS_API_KEY,
  baseURL: "https://ablitmodels.com/v1", // ← the only real change
});
```

---

## Example repositories

Copy-paste, runnable examples for calling the ablitmodels API:

| Repo | Language | Install |
| --- | --- | --- |
| **[ablitmodels-nodejs](https://github.com/AblitModels/ablitmodels-nodejs)** | Node.js (OpenAI SDK) | `npm install` |
| **[ablitmodels-python](https://github.com/AblitModels/ablitmodels-python)** | Python (OpenAI SDK) | `pip install -r requirements.txt` |

Each covers chat, streaming, model listing, multi-turn conversation, tool calling,
and the Anthropic Messages API.

---

## Uncensored & abliterated models

**Abliterated** models are strong open models (GLM 5.3, DeepSeek V4.1) with the
built-in refusal behaviour removed from the weights, so they answer requests
standard models turn down — useful for fiction, role-play, and security research
/ red-teaming. Same capability, same long context, same key and API; you only
change the model string.

| Model | Model id |
| --- | --- |
| GLM 5.3 Flash Uncensored | `glm-5.3-flash-uncensored` |
| GLM 5.3 Uncensored | `glm-5.3-uncensored` |
| GLM 5.3 Abliterated | `glm-5.3-abliterated` |
| DeepSeek V4.1 Flash Abliterated | `deepseek-v4.1-flash-1017-abliterated` |

---

## Low, transparent pricing

Pay only for the tokens you use — **no subscription, no seat fees, no minimums** —
and failed requests are never charged. Cached input is billed at a large discount,
and new keys start with free trial credit.

Representative rates, in **USD per 1M tokens**:

| Model | Input | Output | Cached input |
| --- | --- | --- | --- |
| GLM 5.3 Flash Uncensored | $0.05 | $0.05 | $0.005 |
| DeepSeek V4.1 Flash Abliterated | $0.30 | $0.30 | $0.10 |
| Gemini 4 Argon | $0.60 | $0.60 | $0.10 |
| GPT-6 Astra | $1.30 | $1.30 | $0.12 |
| Claude Opus 5.5 | $1.40 | $1.40 | $0.14 |

See the full, current price list at **[ablitmodels.com/pricing](https://ablitmodels.com/pricing)**.

---

## The two API formats

| Format | Base URL | Auth | Endpoints |
| --- | --- | --- | --- |
| **OpenAI-compatible** | `https://ablitmodels.com/v1` | `Authorization: Bearer sk-…` | `/chat/completions`, `/responses`, `/models` |
| **Anthropic-compatible** | `https://ablitmodels.com` | `x-api-key: sk-…` + `anthropic-version` | `/v1/messages` |

---

## Use it in your editor

ablitmodels works with coding tools that let you bring your own API — **VS Code**
(Cline, Continue, Roo Code), **Claude Code**, **Codex**, and **OpenCode**.

### VS Code

1. Install **Cline**, **Continue**, or **Roo Code** from the Extensions view.
2. In the extension's settings, choose the **Anthropic** provider for Claude
   models, or **OpenAI Compatible** for any model.
3. Enter these values, then start a task:

   | Provider | Base URL | API key | Model |
   | --- | --- | --- | --- |
   | **Anthropic** | `https://ablitmodels.com` | `sk-…` | `claude-opus-5-5` |
   | **OpenAI Compatible** | `https://ablitmodels.com/v1` | `sk-…` | `gpt-6.1-sol` |

The same base URL and key also work with **Claude Code**, **Codex**, and
**OpenCode** — step-by-step setup for each is in the
**[docs](https://ablitmodels.com/docs)**.

---

<div align="center">

**[Get started → ablitmodels.com](https://ablitmodels.com)** · [Documentation](https://ablitmodels.com/docs) · [Pricing](https://ablitmodels.com/pricing)

</div>
