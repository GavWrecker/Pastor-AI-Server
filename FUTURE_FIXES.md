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

## Done

None yet.
