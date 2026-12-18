# Vibraxon

**Unified Multi-Model AI API for Product Teams & SaaS Companies**

[![Website](https://img.shields.io/badge/Website-vibraxon.ai-0052FF?style=flat-square)](https://vibraxon.ai/)
[![Model Catalog](https://img.shields.io/badge/Models-Catalog_%26_Billing-0B1221?style=flat-square)](https://vibraxon.ai/model-catalog)
[![Docs](https://img.shields.io/badge/Docs-Quickstart-00A896?style=flat-square)](https://vibraxon.ai/docs/quickstart)
[![X](https://img.shields.io/badge/X-@Vibraxonai-111827?style=flat-square)](https://x.com/Vibraxonai)
[![Sales](https://img.shields.io/badge/Contact-sales%40vibraxon.ai-2563EB?style=flat-square)](mailto:sales@vibraxon.ai)

Vibraxon is a unified AI model API gateway operated by **Vibraxon Limited** (Hong Kong) under the verified domain [`vibraxon.ai`](https://vibraxon.ai/). Product teams, SaaS companies, and AI engineering teams use Vibraxon to connect global and Chinese frontier models—including **GPT, Claude, Gemini, DeepSeek, GLM, MiniMax, and Seedance video generation**—through a single OpenAI-compatible interface and native protocol guides, with usage-based billing and no mandatory subscriptions.

---

## Supported Model Families & Billing Units

| Model Family | Modality | Billing Unit | Pricing & Access |
| :--- | :--- | :--- | :--- |
| **Claude** (Anthropic) | Text, Coding, Reasoning | Per 1M tokens | Usage-based / [Request quote](https://vibraxon.ai/contact?topic=sales#contact-form) |
| **GPT** (OpenAI) | Text, Multimodal, Reasoning | Per 1M tokens | Usage-based / [Request quote](https://vibraxon.ai/contact?topic=sales#contact-form) |
| **Gemini** (Google) | Text, Multimodal, Image | Per 1M tokens | Usage-based / [Request quote](https://vibraxon.ai/contact?topic=sales#contact-form) |
| **DeepSeek** | Text, Coding, Reasoning | Per 1M tokens | Usage-based / [Request quote](https://vibraxon.ai/contact?topic=sales#contact-form) |
| **GLM** (Z.ai) | Text, Coding, Reasoning | Per 1M tokens | Usage-based / [Request quote](https://vibraxon.ai/contact?topic=sales#contact-form) |
| **MiniMax** | Text, Chat, Multimodal | Per 1M tokens | Usage-based / [Request quote](https://vibraxon.ai/contact?topic=sales#contact-form) |
| **Seedance** | Asynchronous Video Generation | Per billable second or clip | Usage-based / [Request quote](https://vibraxon.ai/contact?topic=sales#contact-form) |

> **Checking live model availability:** Browse the public [Model Catalog](https://vibraxon.ai/model-catalog) for supported endpoints and billing units, then call `GET /v1/models` with your server-side API key to confirm the exact model IDs enabled on your account.

---

## Quick Verification (cURL)

```bash
# 1. Verify the model IDs enabled for your API key
curl -sS "[https://vibraxon.ai/v1/models](https://vibraxon.ai/v1/models)" \
  -H "Authorization: Bearer $VIBRAXON_API_KEY"

# 2. Send a minimal OpenAI-compatible chat request
curl -sS "[https://vibraxon.ai/v1/chat/completions](https://vibraxon.ai/v1/chat/completions)" \
  -H "Authorization: Bearer $VIBRAXON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "YOUR_MODEL_ID_FROM_V1_MODELS",
    "messages": [
      { "role": "user", "content": "Hello from Vibraxon!" }
    ]
  }'
```

*Never commit live API keys to source control or expose them in client-side browser code.*

---

## Developer Documentation & Tools

| Resource | What It Covers | Link |
| :--- | :--- | :--- |
| **Model Catalog** | Live model families, endpoints, and billing units | [`vibraxon.ai/model-catalog`](https://vibraxon.ai/model-catalog) |
| **API Quick Start** | Base URL, Bearer auth, and first request check | [`vibraxon.ai/docs/quickstart`](https://vibraxon.ai/docs/quickstart) |
| **API Reference** | Endpoints, request headers, and response formats | [`vibraxon.ai/docs/api-reference`](https://vibraxon.ai/docs/api-reference) |
| **Model & Endpoint Guide** | Protocol compatibility across Chat, Messages, and Gemini | [`vibraxon.ai/docs/model-guide`](
**Official Profiles:** [Website](https://vibraxon.ai/) · [GitHub](https://github.com/Vibraxon-ai) · [Hugging Face](https://huggingface.co/vibraxon-ai) · [X (@Vibraxonai)](https://x.com/Vibraxonai) · [DEV Community](https://dev.to/vibraxonai) · [F6S](https://www.f6s.com/vibraxon)
