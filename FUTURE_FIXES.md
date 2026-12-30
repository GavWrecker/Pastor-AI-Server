# Future fixes

This file stores ideas for later work. Nothing listed here is implemented yet.

When a new idea comes up, add it under **Open ideas**. When an idea is finished, move it to **Done** and note the date.

How to recall this list later: ask an agent to read `FUTURE_FIXES.md`.

## Open ideas

### 1. Standardize names to the product name

- **Status:** open, not started
- **Added:** 2026-12-29
- **Area:** whole codebase, frontend and backend
- **Idea:** Standardize naming schemes across the entire codebase so frontend and backend names align with the product name.

**Why this is on the list**

The product people see is **Nordin's AI**. The code still uses several older or leftover names. That makes the project harder to learn and harder to instruct agents about.

**Names currently in use**

| Name | Where it shows up | Role today |
|---|---|---|
| Nordin's AI | Flutter welcome text and nav label in `frontend/lib/main.dart` | User-facing product name |
| Pastor-AI / Pastor-AI-Server | `README.md`, `RUNPOD.md`, `install.sh`, `start.sh`, GitHub repo | Server / repo name |
| Pastor Don / the Nordins | Chat system prompt in `backend/app/core/views.py` | Ministry identity in answers |
| Sermon Brain / `SermonBrainApp` | Flutter app class, widget test, `ingest_qdrant.py` | Older internal name |
| `sermon_brain` | Qdrant collection name in config and ingest scripts | Search collection name |
| `flutter_application_1` | `frontend/pubspec.yaml`, web title, Android/iOS labels, Dart imports | Flutter starter leftover |
| `christianai` | vLLM served model name, LoRA paths, compose file | Model / Hugging Face name |
| `pastor_ai` | Django project package `backend/app/pastor_ai/` | Backend project name |

**What “done” would mean later**

- Choose one public product name.
- Choose matching internal names for the Flutter package, Django project, docs, and scripts.
- Keep technical names that must stay different, such as a Hugging Face model id, only when a rename would break a running service.
- Update leftover starter labels such as `flutter_application_1`.

**Do not do this yet.** This is a saved idea only.

### 2. Update README.md to match the current codebase

- **Status:** open, not started
- **Added:** 2026-12-29
- **Area:** documentation, especially `README.md`
- **Idea:** Update `README.md` to the actual LLM being used and everything else that is new or changed in the codebase.

**Why this is on the list**

The root README is the first file a person or agent reads. If it is incomplete or mixed with older setup details, later work starts from the wrong picture.

**What the root README currently says about the LLM**

`README.md` already names the production model as:

- base: `Qwen/Qwen2.5-14B-Instruct-AWQ`
- LoRA: `apophaticai/qwen2.5-14b-christianai-v1`
- served name: `christianai`

That matches `install.sh`, `config.env.example`, and `docker-compose.christianai.yml`. A later README rewrite should keep that production model clear, and also say when a different model is used.

**Older LLM names still present elsewhere**

These are not the current production default, but they can confuse anyone reading the repo:

| File | Older or leftover LLM mention |
|---|---|
| `backend/app/docker-compose.yml` | `RedHatAI/Meta-Llama-3.1-8B-Instruct-quantized.w4a16` |
| `start.sh` line 35 | default `VLLM_MODEL` is still the Llama 3.1 8B id, even though later lines prefer Qwen + LoRA when the LoRA files exist |
| `backend/app/ingest_qdrant.py` | comment about “Llama 3.2 3B” |
| `backend/app/.env.production.example` | sets `VLLM_URL`, but does not name the production Qwen + LoRA model |

**What the root README does not yet explain well**

The current README is mostly install and restart commands. A later update should also document the current app, including:

- user-facing product name **Nordin's AI**
- Flutter chat, sermon source links, prayer form, and login screens
- mock auth and mock prayer defaults (`USE_MOCK_AUTH`, `USE_MOCK_PRAYER`)
- backend APIs such as `/api/chat/`, `/api/prayer-requests/`, and ingested-document routes
- Django admin upload/ingestion, which is separate from `ingest_sermons.sh`
- privacy and topic checks: PII redaction and the scope gate
- PostgreSQL chat history and prayer storage
- two deploy paths: RunPod native scripts vs older Docker Compose
- leftover docs, especially `frontend/README.md`, which is still the Flutter starter text

**What “done” would mean later**

- `README.md` names the real production LLM and how it is served.
- `README.md` describes the current frontend, backend, data stores, and ingest paths.
- Other docs that still describe old models or starter-project text are updated or clearly marked as older paths.
- A new reader can tell which setup is current production.

**Do not do this yet.** This is a saved idea only.

### 3. Delete unused files and simplify the codebase

- **Status:** open, not started
- **Added:** 2026-12-29
- **Area:** whole codebase
- **Idea:** Clear out files that are no longer used, including Docker-related files and other unused leftovers, so the codebase is simpler.

**Why this is on the list**

The repo still contains older deploy files, starter leftovers, and unused packages. Those extras make the project harder to learn and easier to misunderstand.

**Important caution before any deletion**

Lesson 2 described some files as “ignore for now” or “older path.” That is not the same as proven unused. Current RunPod production uses `install.sh` and `start.sh`. The Docker files are still documented in `backend/app/DEPLOY_PRODUCTION.md`. A later cleanup must confirm each file is unused before deleting it.

**Likely cleanup candidates to review later**

| Path | Why it is on the review list |
|---|---|
| `backend/app/docker-compose.yml` | Older Docker deploy path; still names the Llama 3.1 8B model |
| `backend/app/Dockerfile` | Used by that Docker path |
| `backend/app/nginx/` | Used by that Docker path |
| `backend/app/DEPLOY_PRODUCTION.md` | Human docs for that Docker path |
| `backend/app/.env.production.example` | Example settings for that Docker path |
| `backend/app/.dockerignore` | Docker build helper |
| `docker-compose.christianai.yml` | Optional vLLM-only Compose file; `install.sh` does not use it |
| `frontend/README.md` | Still the Flutter starter README |
| `frontend/test/widget_test.dart` | Stale starter test that no longer matches the current UI |
| `frontend/android/`, `ios/`, `linux/`, `macos/`, `windows/` | Flutter platform scaffolding; current product is served as web |
| `backend/app/requirements.txt` entry `langchain-chroma` | Old Chroma package; runtime search uses Qdrant |
| `frontend/pubspec.yaml` entry `scroll_to_index` | Listed as a dependency, but not imported in `frontend/lib/` |
| `backend/app/ingest_qdrant.py` commented Chroma block | Dead commented code inside a script that is still used |

**Do not treat these as unused without a later check**

| Path | Why it may still be needed |
|---|---|
| `install.sh`, `start.sh`, `apply-tokens.sh`, `ingest_sermons.sh` | Current RunPod production path |
| `backend/app/ingest_qdrant.py` | Still called by `ingest_sermons.sh` |
| `frontend/build/web/` | Generated site that Django serves |
| `frontend/web/` | Browser shell for the Flutter web app |
| `backend/app/pastor_ai/`, `backend/app/core/` | Live server code |

**What “done” would mean later**

- Confirm which files and packages are unused.
- Delete only the confirmed leftovers.
- Keep any older deploy path that is still intentionally supported, or document that it was removed.
- Leave the repo easier to read: current production files stay, unused extras go.

**Do not do this yet.** This is a saved idea only.

### 4. Make Stop fully cancel the in-flight chat answer

- **Status:** open, not started
- **Added:** 2026-12-29
- **Area:** frontend chat, and backend chat history if a stopped request can still finish
- **Idea:** Add a proper Stop that fully closes the client for that answer, and do not leave a stopped or unwanted answer in Django chat history.

**Why this is on the list**

The Stop button currently updates the screen without cancelling the real `/api/chat/` request.

**What happens today**

1. `_submitMessage` creates `_activeClient`, but the real request goes through `ApiService` / `ApiClient`, which use a different HTTP client.
2. Stop closes only `_activeClient` and shows `_Response cancelled by user._` on the screen.
3. Django still finishes the original request: search, model answer, and saving a `ChatMessage`.
4. When the real answer returns, the frontend sees `_activeClient == null` and does not show that answer.
5. The cancelled message itself is only on the screen. Django does not save the text “Response cancelled by user.” It can still save the real answer the person tried to stop.

**What “done” would mean later**

- Stop closes the same client that sent that chat request.
- The in-flight answer does not continue as if the person were still waiting.
- Django history does not keep an answer the person stopped.
- The screen and the saved history stay consistent.

**Do not do this yet.** This is a saved idea only.

### 5. Stop showing success for mock login and mock prayer

- **Status:** open, not started
- **Added:** 2026-12-29
- **Area:** frontend auth and prayer form
- **Idea:** Clients should not be told that login or a prayer request succeeded when the real backend work did not happen.

**Why this is on the list**

`USE_MOCK_AUTH` and `USE_MOCK_PRAYER` both default to `true`. The committed production web build in `frontend/build/web/main.dart.js` still contains the mock login and mock prayer paths.

**What happens today**

- Mock login and mock register accept typed details, invent a fake token, and show the person as signed in. Django has no `/api/auth/` routes, including no `/api/auth/register/`.
- Creating an account does not create a Django user. The name, email, and password are not stored as a real backend account.
- The login screen says “Sign in to save your chat history across devices,” but chat history is not synced from the server.
- The only mock-auth warning is on the profile sheet after sign-in: “Demo mode: auth is mocked until Django endpoints are ready.” The register and login forms do not show that warning before submit.
- Mock prayer waits briefly, then shows “Your prayer request has been received. Our prayer team will be lifting you up.” The prayer is not saved. The real route `POST /api/prayer-requests/` exists, but the default frontend build does not call it.
- Chat is not mocked. Real questions still go to `/api/chat/`.

**What “done” would mean later**

- A public client never sees a success message for login or prayer unless the real backend succeeded.
- Mock mode is either removed, or limited to local development and clearly labeled before the person submits.
- Production builds call the real prayer API, and login is either fully implemented or not presented as a real account sign-in.

**Do not do this yet.** This is a saved idea only.

### 6. Create real backend accounts and save chat history to them

- **Status:** open, not started
- **Added:** 2026-12-29
- **Area:** frontend auth, backend auth, and chat history
- **Idea:** When someone creates an account, actually create that account in the backend, and save and reload their chats as that person’s history.

**Why this is on the list**

The register and login screens look like real accounts. Today they are not. Chat saving and account identity are also disconnected.

**What happens today**

- `RegisterScreen` calls mock register. The backend never receives the new account.
- The browser can remember the fake signed-in look after refresh. That is not a backend account.
- Real chat questions are saved in Django as `ChatMessage` rows. Those rows are keyed by `session_id` only. `ChatMessage` has no user field.
- Guest chats and signed-in chats are stored the same way. Creating an account does not attach old or new chats to that person.
- After a signed-in chat, the frontend may save the current `sessionId` in the browser for that fake user id. It does not download old messages.
- The on-screen chat list lives only in website memory. Refreshing the page clears the visible bubbles.
- The backend uses saved `ChatMessage` rows as hidden memory for the next answer in the same `session_id`. It does not send that history back to the website.
- The sidebar still says chat history will appear once backend sync is connected.

**What “done” would mean later**

- Register, login, logout, and session restore talk to real backend auth routes.
- A created account exists in the backend, with the password stored safely.
- Chat messages are tied to the signed-in user, not only to a browser `session_id`.
- After login or refresh, the website can reload that person’s saved chats.
- Guest use can stay available, but guest history and account history are clearly different.
- Screen text no longer promises saved account history until that history actually works.

**Do not do this yet.** This is a saved idea only.

## Done

None yet.
