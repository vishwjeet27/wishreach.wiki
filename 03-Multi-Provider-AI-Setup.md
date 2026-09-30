# 03. Multi-Provider AI Setup

WishReach features an extensible, multi-provider AI inference gateway. Users are not locked into a single proprietary API; instead, the platform supports high-speed cloud LPU inference, proprietary frontier models, and 100% offline local inference via Ollama.

---

## Supported AI Providers & Model Matrix

| Provider | Default Model | Capabilities | Endpoint & Protocol |
| :--- | :--- | :--- | :--- |
| **Groq (Default)** | `gpt-oss-120b` | High-speed text generation, streaming | OpenAI-compatible HTTPS API |
| **OpenAI** | `gpt-4o` | Text generation, vision extraction | `https://api.openai.com/v1` |
| **Google Gemini** | `gemini-1.5-flash` | Text generation, vision extraction | `https://generativelanguage.googleapis.com` |
| **Anthropic** | `claude-3-5-sonnet` | Advanced nuanced copy, vision | `https://api.anthropic.com/v1` |
| **Local Ollama** | `llama3.2` | 100% offline, local GPU inference | `http://localhost:11434/v1` |

---

## Provider Setup Walkthrough

### 1. Groq (Default High-Speed LPU Provider)
Groq provides near-instantaneous token streaming via Language Processing Units (LPUs).

1. Obtain an API key from the [Groq Console](https://console.groq.com/keys).
2. In WishReach, navigate to **Settings > AI Providers**.
3. Under the Groq section, paste your key (`gsk_...`).
4. Click **Save & Verify Key**. The platform executes an authenticated handshake against `/models` to confirm validity.
5. Select your default model:
   - **`gpt-oss-120b`** (Recommended default for comprehensive B2B sequences)
   - `llama-3.3-70b-versatile` (Exceptional creative versatility)
   - `llama-3.1-8b-instant` (Ultra-low latency for instant drafting)

### 2. OpenAI
1. Obtain an API key from the [OpenAI Platform](https://platform.openai.com/api-keys).
2. In WishReach Settings, select **OpenAI**.
3. Enter your secret key (`sk-proj-...`) and verify.
4. Select between `gpt-4o` or `gpt-4o-mini`. OpenAI can also serve as the primary vision engine for screenshot extraction.

### 3. Google Gemini
1. Create an API key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Enter your key in WishReach Settings.
3. Select `gemini-1.5-flash` or `gemini-1.5-pro`. Both models natively support multimodal vision analysis.

### 4. Anthropic Claude
1. Obtain an API key from the [Anthropic Console](https://console.anthropic.com/settings/keys).
2. Enter your key (`sk-ant-...`) and test connectivity.
3. Choose `claude-3-5-sonnet` for high-empathy, nuanced B2B messaging.

### 5. Local Ollama (Completely Offline & Air-Gapped)
For enterprise teams with strict data sovereignty mandates prohibiting external API calls:

1. Install and launch [Ollama](https://ollama.com) on your local workstation.
2. Pull your desired models via terminal:
   ```bash
   ollama run llama3.2
   ollama run mistral
   ```
3. In WishReach Settings, enable **Ollama**.
4. Set the Base URL (defaults to `http://localhost:11434/v1`).
5. Click **Fetch Local Models**. WishReach queries the local daemon and populates the available model selector.
6. When Ollama is active, outreach sequences are generated completely on your local workstation GPU/CPU with zero outbound network calls.

---

## Token Streaming & Real-Time IPC Feedback

WishReach implements real-time Server-Sent Events (SSE) streaming from the AI provider to the user interface:

```
[ AI Inference Gateway ]
          |
          | HTTPS Chunk Stream (data: {"choices": [{"delta": {"content": "..."}}]})
          v
[ Main Process (src/main/ai/client.js) ]
          |
          | ipcMain.emit('ai:stream-chunk', { fieldKey, delta })
          v
[ Preload ContextBridge ]
          |
          | window.wishreach.ai.onStreamChunk(callback)
          v
[ Renderer UI (Live Typewriter Render) ]
```

- Content fields (Subject Line, Opening Hook, Body, LinkedIn Message) stream live as tokens are synthesized.
- A live generation indicator with timer and model badge is displayed in the workbench toolbar.
- The generation pipeline can be aborted at any time by clicking **Stop Generation**.
