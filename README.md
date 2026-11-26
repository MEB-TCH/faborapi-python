# Faborapi — Low-Cost OpenAI-Compatible AI Gateway

Access the world's leading LLMs (Claude 3.5 Sonnet, GPT-4o, Gemini 2.5, Grok 2) through a single OpenAI-compatible API endpoint at verified discount tariffs.

- **Website**: [https://faborapi.com](https://faborapi.com)
- **Documentation**: [https://faborapi.com/docs](https://faborapi.com/docs)
- **Model Pricing**: [https://faborapi.com/pricing](https://faborapi.com/pricing)

---

## ⚡ Quickstart (Python)

Switching from OpenAI to Faborapi requires changing only 2 lines in your existing code:

```python
from openai import OpenAI

client = OpenAI(
    api_key="your_faborapi_api_key",
    base_url="https://faborapi.com/v1"
)

response = client.chat.completions.create(
    model="claude-sonnet-5-5",  # or gpt-5.6-terra, gemini-2.5-pro, etc.
    messages=[
        {"role": "user", "content": "Explain quantum computing in 2 sentences."}
    ]
)

print(response.choices[0].message.content)
```

## 🛠️ cURL Example

```bash
curl https://faborapi.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_FABORAPI_API_KEY" \
  -d '{
    "model": "claude-sonnet-5-5",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

## 💰 Why Faborapi?

- **Zero changes to your workflow**: Native OpenAI SDK compatibility.
- **Unified billing**: One balance for Claude, OpenAI, Google, and xAI models.
- **Crypto & Card payments**: Instant top-up with USDC/Crypto or Credit Card.
- **No subscription lock-in**: Pay only for what you consume.

Get your API key at [faborapi.com](https://faborapi.com).
