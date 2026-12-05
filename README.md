# career_choice

A small FastAPI demo built during SIH (Smart India Hackathon) that exposes a career-guidance chat endpoint backed by a local Ollama model named `career`, alongside a simple in-memory user API. My first API project, so please be gentle.

## Features

- `POST /model-response`: sends a prompt to the local Ollama model `career` and returns its reply
- Minimal user endpoints (list, get by ID, create) over an in-memory list, with duplicate-email checks
- Pydantic request/response models with email validation
- Basic logging and permissive CORS (all origins) for development
- `test_api.py`: a small client script that calls the model endpoint

## Tech stack

Python, FastAPI, Uvicorn, Pydantic, Ollama Python client.

## Project structure

```
.
├── main.py           # FastAPI app and routes
├── model.py          # get_response(): calls ollama.chat with model "career"
├── test_api.py       # manual client for POST /model-response
└── requirements.txt
```

## Setup

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   pip install email-validator requests   # needed for EmailStr and test_api.py, not yet in requirements.txt
   ```

2. Install [Ollama](https://ollama.com) and make sure a model named `career` exists locally (`ollama list`). The repo does not include a Modelfile for it, so you need to create it yourself (for example with `ollama create career -f <Modelfile>`), or change the model name in `model.py`.

## Running

```bash
uvicorn main:app --reload
```

The API runs on `http://127.0.0.1:8000`; interactive docs are at `/docs`.

Try the model endpoint:

```bash
python test_api.py
# or
curl -X POST http://127.0.0.1:8000/model-response \
  -H "Content-Type: application/json" \
  -d '{"prompt": "What course should I take?"}'
```

## API endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/users` | List all users |
| GET | `/users/{user_id}` | Get a user by ID (404 if missing) |
| POST | `/users` | Create a user (`{"name", "email"}`), 400 on duplicate email |
| POST | `/model-response` | `{"prompt": "..."}` -> `{"response": "..."}`, 400 on empty prompt |

## Limitations

- Users are stored in memory and reset on restart; there is no update/delete.
- CORS allows all origins; tighten it before any real deployment.
- `model.py` has an unused `store_data()` helper.
- `test_api.py` is a manual script, not an automated test suite.
