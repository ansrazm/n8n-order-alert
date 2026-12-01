# n8n Order Alert Webhook + AI Summary

A self-hosted n8n workflow that receives order events over a webhook, verifies an HMAC-SHA256 signature, summarizes valid orders with an LLM, and sends the result to Telegram. Requests with a bad signature are rejected with HTTP 401 before any LLM call is made.

```
Webhook (POST) -> Verify Signature (HMAC) -> Signature valid? -+-> AI Summary (LLM) -> Telegram Alert -> 200
                                                               +-> 401
```

The signature check mirrors how payment-gateway webhooks work in my Dragon Store project: verify first, process after.

## What I built

- **Signature verification** in an n8n Code node: HMAC-SHA256 over the request body with a shared secret, compared in constant time (`crypto.timingSafeEqual`).
- **Branching**: invalid signature returns 401 immediately, so unsigned traffic never reaches the LLM or Telegram.
- **LLM step**: an HTTP Request node calling the OpenRouter chat completions API (OpenAI-compatible format). The prompt asks for a two-sentence order summary in Indonesian and a `PERLU DICEK` ("needs review") flag when something looks off: odd amount, strange status, or missing data.
- **Alert**: the summary is sent to a Telegram chat through a bot.
- Self-hosted with Docker Compose; secrets and the model name come from environment variables.

## LLM used

| Item | Value |
|---|---|
| Provider / API | OpenRouter (`https://openrouter.ai/api/v1/chat/completions`) |
| Model | set by `OPENROUTER_MODEL` in `.env`; tested end to end with a free-tier NVIDIA Nemotron model |
| Max output | 300 tokens per order |

The request and response use the OpenAI-compatible format, so switching to another OpenRouter model is a one-line `.env` change. Pointing the node at a different provider (OpenAI, Gemini's OpenAI-compatible endpoint, a local Ollama server) means changing the URL and auth header in the AI Summary node; I have not tested those.

## Stack

n8n (Docker) · OpenRouter · Telegram Bot API · Node `crypto` (HMAC)

## Setup

1. Copy `.env.example` to `.env` and fill in `WEBHOOK_SECRET`, `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` and `TELEGRAM_CHAT_ID`.
2. Run `docker compose up -d`, open http://localhost:5678 and create the owner account.
3. Import `workflow.json` (Workflows > Import from file).
4. In the Telegram Alert node, create a credential with the bot token from @BotFather. Send the bot one message first so it can message your chat.
5. Click Execute workflow (test mode) and run the curl commands below. For continuous use, activate the workflow and call `/webhook/order-alert` instead of `/webhook-test/order-alert`.

`docker-compose.yml` sets `NODE_FUNCTION_ALLOW_BUILTIN=crypto` (so the Code node can use `crypto`) and `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` (so nodes can read the variables from `.env`).

## Test

```bash
BODY='{"order_id":"DS-1042","customer":"budi","item":"Diamond 86","amount":25000,"status":"paid"}'
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$WEBHOOK_SECRET" | awk '{print $2}')

# valid signature -> 200 + Telegram alert
curl -X POST http://localhost:5678/webhook-test/order-alert \
  -H "Content-Type: application/json" -H "x-signature: $SIG" -d "$BODY"

# wrong signature -> 401, no LLM call, no alert
curl -i -X POST http://localhost:5678/webhook-test/order-alert \
  -H "Content-Type: application/json" -H "x-signature: wrong" -d "$BODY"
```

The signature is computed over `JSON.stringify` of the parsed body, so send compact JSON (no extra spaces) like the example above.

## Known limitations

- The HMAC is computed over the re-serialized JSON, not the raw request bytes. This works when the sender uses the same compact serialization; a production setup should verify the raw body.
- No timestamp or nonce, so a captured valid request could be replayed.
- If the LLM call fails, the workflow stops at that node and no 200 is returned. There is no retry or fallback alert yet.
- Free-tier models can be rate limited or slow; there is no fallback model.
