# MASTER PROMPT — Build a multi-agent LangGraph app teaching all 10 LangGraph concepts

> Paste everything below this line into your AI coding assistant as ONE prompt.
> Based on the HERE AND NOW AI LangGraph course: episode 1 ("LangGraph in 10 concepts") and
> episode 2 ("Caramel AI travel desk" multi-agent project). Tested reference code:
> `tutorials/langgraph-course/01-ten-concepts/` and `tutorials/langgraph-course/02-travel-desk/`.

---

## THE PROMPT (copy everything below this line)

You are building **Caramel AI Research Desk** — a multi-agent LangGraph application that plans a
research trip end to end, and that demonstrates **all 10 LangGraph concepts** in one working project.
Build it in the order given, verifying each phase before moving on. Do not skip phases. No TODOs.

### Ground rules (apply to every file you write)

- Work only in the files the phases name. Put a short plain-English comment on every non-obvious line.
- Never put explanations or code fences inside a file.
- If a library's behavior is unclear, read its installed source instead of guessing.
- If a check does not produce the expected result, stop and show me the output.
- Never ask for, print, or hardcode API keys. Keys live in `.env` only; `.env` is gitignored.
- American English spellings everywhere. Python 3.13 with type hints on every public function.

### Tech stack (fixed)

| Layer | Choice |
|---|---|
| Language | Python 3.13, managed with `uv` |
| Agent framework | LangGraph (`StateGraph`, `Send`, `interrupt`, `Command`, checkpointers, stores) |
| LLM | Ollama local `qwen3.5:4b` via `langchain-ollama`; **auto-pull:** check `GET /api/tags`, and if the model is missing call `POST /api/pull` and show progress. If Ollama is unreachable, print a clear "start Ollama" message — never crash. |
| Provider switch | **All LLM settings live in ONE separate file, `llm_config.py`**: providers (ollama-local default, ollama-cloud, openrouter), models, temperature, thinking on/off. One `llm.py` factory reads it; the UI can change any setting at runtime. |
| Web | FastAPI + a single chat HTML page (plain JS, streaming via NDJSON) |
| Storage | SQLite: `data/checkpoints.db` (LangGraph `SqliteSaver`), `data/memory.db` (`SqliteStore`), `data/bookings.db` (app data) |
| Tests | `pytest`, no model or internet needed (mock the LLM) |

### The app

A chat screen where a traveler asks the desk to plan a research trip. The graph:

```text
   you ──► supervisor ──► (unclear) ──► clarify ──► you
              │
              ├─ Send ─► weather agent ─┐   (get_weather: Open-Meteo, free, no key)
              └─ Send ─► hotel agent  ──┤   (find_hotels: data/hotels.json)
                                        ▼
                                      plan ──► approval (interrupt) ──► book ──► bookings.db + outbox/
                                                         └──► cancel (nothing booked, nothing sent)
```

- **Supervisor** reads the request, checks what it heard (city, date, nights, budget), remembers the
  traveler's wishes in long-term memory (not the budget — a budget is for one trip), and routes.
- **Weather agent** and **hotel agent** are specialist agent-loops that run **in parallel** via `Send`.
- The plan **streams** into the chat word by word.
- The graph **pauses** (`interrupt`) and asks a person: Approve or Reject.
- Only after Approve, the **booking agent** writes the booking to SQLite and a confirmation email
  into an `outbox/` folder (nothing is really sent).

---

## Phase 0 — Skeleton

1. `uv init --python 3.13 --bare`; `uv add langgraph langchain langchain-ollama langchain-openai fastapi "uvicorn[standard]" httpx python-dotenv pytest`.
2. `.env`: `OPENROUTER_API_KEY=` (empty by default), `OLLAMA_API_KEY=` (optional, for ollama-cloud).
   `.gitignore`: `.env`, `.venv/`, `__pycache__/`, `data/*.db`, `outbox/`.
3. `llm_config.py` — **the one separate file that defines every LLM option** (a must-have feature;
   no other file may hardcode a model id, temperature, or thinking flag):

   ```python
   # llm_config.py — the single file that defines every LLM option
   PROVIDERS = {
       "ollama-local": {
           "models": {"qwen3.5:4b": {"temperature": 0.2, "thinking": False}},
           "base_url": "http://localhost:11434",
       },
       "ollama-cloud": {
           "models": {"qwen3:4b": {"temperature": 0.2, "thinking": False}},
           "env_key": "OLLAMA_API_KEY",
       },
       "openrouter": {
           "models": {"qwen/qwen4-35b-a3b": {"temperature": 0.2, "thinking": False}},
           "env_key": "OPENROUTER_API_KEY",
       },
   }
   DEFAULT = {"provider": "ollama-local", "model": "qwen3.5:4b", "temperature": 0.2, "thinking": False}
   ```

4. `llm.py`: one factory that reads `llm_config.py` and builds the chat model from the active settings —
   provider, model, `temperature`, and **thinking on/off** (Qwen4: `reasoning={"effort": ...}` vs off;
   Ollama: the reasoning flag / `/no_think`). Ollama auto-pull logic (`GET /api/tags`, `POST /api/pull`
   with progress) before the first call. Active settings are stored in `data/settings.db` (or a JSON
   file) so they survive restarts and can be changed at runtime.
5. Check: `uv run python -c "from llm import chat_model; print(chat_model().invoke('Say ok').content)"`.

## Phase 1 — State and tools (concept 2: state rules)

1. `caramel/state.py`: the shared notepad (TypedDict state) with reducers — `add_messages` for the
   conversation, `operator.or_` merge for parallel agent reports. Comment every field: what it holds,
   who writes it, and its rule (replace vs add).
2. `caramel/tools.py`: `get_weather(city, date)` calling the free Open-Meteo API (no key), and
   `find_hotels(city, budget)` reading `data/hotels.json` (make up ~8 sample hotels across cities).
3. Check: a small script calls both tools and prints results.

## Phase 2 — Specialist agents (concept 4: the agent loop)

1. `caramel/agents.py`: `make_specialist(name, tools, system_prompt)` — each specialist is a small
   compiled graph: think → (tool call? → tool → back to think) → done. Each specialist is itself a
   compiled LangGraph (a subgraph, concept 10).
2. Check: run the weather specialist alone on "Will it rain in Lisbon on December 20?" and print the loop.

## Phase 3 — Supervisor and routing (concepts 1 and 3)

1. `caramel/supervisor.py`: reads the request, extracts city/date/nights/budget with tolerant parsing
   (`December 20`, `2026-12-20`, `tomorrow`, `under 150 euros`, `max 120`; default budget 300/night);
   if anything is missing or unreadable, route to `clarify` which asks the human. Otherwise route with
   conditional edges and fan out one `Send` per specialist **in parallel** (concept 8).
2. `caramel/booking.py`: `plan` node merges the two reports into one plan; `after_plan` routes to the
   approval interrupt; `decided` routes Approve → `book`, Reject → `cancel`.
3. Check: an unclear request ("Can you book me a hotel?") makes the desk ask; a full request fans out
   to both agents and produces a plan.

## Phase 4 — Persistence, interrupt, time travel (concepts 5, 6, 7)

1. `caramel/graph.py`: wire everything into one `StateGraph` with `SqliteSaver` on `data/checkpoints.db`
   (concept 5: every chat is a thread; a restart never loses state) and `SqliteStore` on `data/memory.db`
   for long-term memory (concept 9: the supervisor reads/writes traveler wishes via `runtime.store`;
   budget is NOT remembered).
2. Approval uses `interrupt()` (concept 6); resuming uses `Command(resume=...)`. Every Approve button
   carries the id of its own question, so a stale card can never approve a newer trip.
3. `change_mind.py` (concept 7): `get_state_history` → pick a save point → `update_state` (change the
   city) → replay only the two agents and the plan.
4. Check: stop the server mid-approval, restart, reload — the question is still there. `change_mind.py`
   re-plans a different city from a save point.

## Phase 5 — Web app with streaming (concept 10)

1. `app.py` (FastAPI): `POST /chat` streams NDJSON — one event per graph step, with
   `stream(..., subgraphs=True)` so each specialist's steps are visible (concept 10); the plan streams
   word by word; `POST /approve` and `POST /reject` resume the interrupted graph; `GET /history` lists
   threads; `POST /new` starts a fresh thread; `GET /settings` and `PUT /settings` read/change the LLM
   settings (provider, model, temperature, thinking — all from `llm_config.py`; changes apply from the
   next message).
2. `web/chat.html`: chat screen with the Approve/Reject buttons, a step timeline showing which node is
   running, a "New chat" button, and an **LLM settings panel**: provider dropdown, model dropdown,
   temperature slider, thinking on/off toggle (backed by `GET/PUT /settings`; shows pull progress when
   a model is auto-pulling). Plain JS only; never inject model text as HTML.
3. Check: full happy path in the browser — request → parallel agents → streamed plan → Approve →
   booking in `data/bookings.db` + email in `outbox/`. Then Reject → nothing booked.

## Phase 6 — Tests and the concept map

1. `tests/test_desk.py`: at least 10 tests with a mocked LLM (no Ollama, no internet): state reducers,
   request parsing (every date/budget format), routing (clarify vs fan-out), interrupt/resume, stale
   approval rejection, booking write, cancel path, memory read/write, budget not remembered.
2. `CONCEPTS.md`: a table mapping each of the 10 LangGraph concepts to the exact file and function
   where it is used (same style as the episode's README table).
3. Run `uv run pytest` — all green.

## Phase 7 — Final verification (do all of these and show me the output)

1. `uv run pytest` → all tests pass.
2. `uv run app.py` → full trip in the browser with Approve; booking + outbox email exist.
3. New chat: "Now book Porto too, 2 nights from December 23." → the remembered wish ("quiet") changes
   the hotel pick; the budget is not remembered.
4. Restart the server while waiting for approval → the question survives.
5. `uv run change_mind.py` → time travel re-plans from a save point.
6. In the UI settings panel: switch provider to openrouter, change temperature (e.g. 0.9), toggle
   thinking off/on → the same flow works with Qwen4 and the new settings apply from the next message.

### Deliverables

- `README.md`: setup (uv, Ollama, `ollama pull qwen3.5:4b`), how to run, the concept map, demo script.
- Every file above, complete and runnable. No placeholders.

---

## END OF PROMPT

---

# The 10 LangGraph concepts this project teaches

| # | Concept | Where it lives in this project |
|---|---|---|
| 1 | The graph: state, nodes, edges | `graph.py` (`StateGraph`, `add_node`, `add_edge`) |
| 2 | State rules (reducers) | `state.py` (`add_messages`, `operator.or_`) |
| 3 | Routing (conditional edges) | `supervisor.py`, `booking.py` |
| 4 | The agent loop | `agents.py` (`make_specialist`) |
| 5 | Persistence (checkpointers) | `graph.py` (`SqliteSaver`, threads) |
| 6 | Human in the loop (`interrupt`) | `booking.py`, `app.py` (`Command(resume=...)`) |
| 7 | Time travel | `change_mind.py` (`get_state_history`, `update_state`) |
| 8 | Parallel steps (`Send`) | `supervisor.py` |
| 9 | Long-term memory (stores) | `supervisor.py` (`runtime.store`, `SqliteStore`) |
| 10 | Subgraphs and streaming | `agents.py`, `app.py` (`stream(subgraphs=True)`) |

# Skills needed to build this app (checklist)

1. **Python + LangGraph** — StateGraph, reducers, conditional edges, agent loops, Send, interrupt/Command, checkpointers, stores, subgraphs, streaming
2. **LLM + tools** — Ollama local models (auto-pull), OpenRouter, tool calling, one `llm_config.py` settings file (provider, model, temperature, thinking) with a runtime UI switch
3. **FastAPI web app** — NDJSON streaming to a chat page, resume-interrupted-graph endpoints
4. **SQLite + pytest** — three databases (checkpoints, memory, bookings), tests with a mocked LLM