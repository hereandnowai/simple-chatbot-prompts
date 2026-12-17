# MASTER PROMPT — Build a simple Chatbot (React UI + OpenRouter / Ollama switch)

> A tiny teaching project: one lesson that shows two ways to talk to an LLM —
> calling a hosted model through the **OpenRouter API**, and running an **open-weights model
> locally with Ollama**. Paste everything below this line into your AI coding assistant as ONE prompt.
> Buildable in a few minutes. Nothing complicated: no database, no RAG, no auth, no agents.

---

## THE PROMPT (copy everything below this line)

You are building **Simple Chat** — the smallest possible chatbot that teaches one lesson:
the same chat UI can talk to two different LLM backends, and switching between them is just a
dropdown. One backend calls a hosted model through the **OpenRouter API** (an LLM reached over
HTTP with an API key). The other runs an **open-weights model locally with Ollama** (no key, no
internet, the model runs on this computer).

### Ground rules

- Keep it SIMPLE. No database, no auth, no streaming required (a single response is fine),
  no build tooling beyond Vite. If a feature is not listed below, do not add it.
- American English. Short plain-English comments on non-obvious lines.
- Never hardcode or print API keys. The OpenRouter key lives in a `.env` file the user fills in.
- If a check does not produce the expected result, stop and show me the output.

### Tech stack (fixed)

| Layer | Choice |
|---|---|
| Frontend | React + TypeScript + Vite, plain CSS (no framework needed) |
| Backend | Python 3.13 + FastAPI + uvicorn, managed with `uv` |
| OpenRouter | `qwen/qwen4-35b-a3b` via the OpenAI-compatible API (`https://openrouter.ai/api/v1`) using `httpx` — one plain HTTP POST, no LangChain, so the lesson shows it is "just an API call" |
| Ollama | local `http://localhost:11434/api/chat` with model `qwen3.5:4b` — also one plain HTTP POST |
| Switch | a dropdown in the UI: "OpenRouter (cloud)" or "Ollama (local)" |

### Steps

1. **Skeleton.** `uv init --python 3.13 --bare` for `backend/`; `npm create vite@latest frontend -- --template react-ts` for the UI.
   Backend deps: `uv add fastapi "uvicorn[standard]" httpx python-dotenv`.
   `.env` with `OPENROUTER_API_KEY=` (the user pastes their key; the assistant never reads or prints it).
   `.gitignore`: `.env`, `.venv/`, `node_modules/`, `__pycache__/`.

2. **Backend `main.py`** (FastAPI, one endpoint):
   - `POST /chat` with body `{"message": "...", "provider": "openrouter" | "ollama"}`.
   - **OpenRouter branch:** one `httpx.post` to `https://openrouter.ai/api/v1/chat/completions` with
     the `Authorization: Bearer <key>` header, model `qwen/qwen4-35b-a3b`, and the user's message.
     Comment every line — this branch IS the lesson "an LLM is just an API call".
   - **Ollama branch:** one `httpx.post` to `http://localhost:11434/api/chat` with model `qwen3.5:4b`.
     Before calling, check `GET http://localhost:11434/api/tags`; if Ollama is not running, return a
     friendly error: "Ollama is not running. Start the Ollama app, then run: ollama pull qwen3.5:4b".
     If the model is missing, return: "Run: ollama pull qwen3.5:4b".
   - CORS enabled for `http://localhost:5173`.
   - Keep the whole conversation in the browser (the frontend sends the message history each time);
     the backend stores nothing.

3. **Frontend** (one page, plain CSS, dark theme):
   - A chat area (user bubbles right, assistant bubbles left), an input box, a Send button.
   - A **provider dropdown** at the top: "OpenRouter (cloud, needs API key)" / "Ollama (local, free)".
     A small hint line under it explains what the selected provider means.
   - A "thinking..." indicator while waiting; show backend error messages (like the Ollama-not-running
     hint) as a red bubble.
   - Vite proxy `/api` → `http://127.0.0.1:8000`.

4. **Checks (do all and show me the output):**
   - `uv run uvicorn main:app --port 8000` starts without errors.
   - With Ollama stopped: choose Ollama, send a message → the friendly "start Ollama" hint appears.
   - With Ollama running and `qwen3.5:4b` pulled: choose Ollama, ask "What is RAG? One sentence."
     → a real answer, and the terminal shows the request hitting localhost:11434.
   - With the OpenRouter key in `.env`: choose OpenRouter, same question → a real answer from the cloud.
   - Switch the dropdown mid-conversation → both providers answer in the same chat.

5. **README.md**: two short sections — "Way 1: OpenRouter (an LLM as an API call)" and
   "Way 2: Ollama (an LLM on your own computer)" — each with the exact curl command that proves it
   (`curl` to OpenRouter with the key; `curl` to localhost:11434), plus setup steps
   (uv, npm, Ollama download link, `ollama pull qwen3.5:4b`).

### Deliverables

- `backend/main.py`, `backend/.env.example`, `frontend/` (Vite React-TS), `README.md`. Complete and runnable. No placeholders.

---

## END OF PROMPT

---

# What this lesson teaches

1. **An LLM can be just an API call** — one HTTP POST to OpenRouter with a key and a model name.
2. **Open-weights models run locally** — Ollama serves the same kind of chat over localhost, free, no key.
3. **The UI does not care** — switching backends is one dropdown; the chat contract is identical.

# Skills needed (checklist)

1. **React + TypeScript** — one chat page, Vite, fetch to a backend
2. **FastAPI** — one POST endpoint, CORS, calling other APIs with httpx
3. **OpenRouter API** — OpenAI-compatible chat completions with a Bearer key
4. **Ollama** — local `/api/chat` and `/api/tags`, `ollama pull`