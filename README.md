# Medical RAG Assistant

This repository contains a FastAPI-based medical retrieval-augmented generation (RAG) assistant. The backend is being built around LangChain, Groq chat models, and retriever/vector-store integrations so the assistant can answer medical questions from trusted source material.

The current codebase is small, but the main pieces already in place are:

- `server/main.py` for the FastAPI application and middleware setup.
- `server/modules/llm.py` for model and retrieval integration.
- `server/logger.py` for centralized logging.
- `middleware/exception_handlers.py` for request error handling.
- `client/` as the frontend workspace placeholder.

## What This Project Is For

The goal is to provide a medical assistant that can:

- retrieve information from curated medical documents,
- generate grounded responses with an LLM,
- keep responses consistent with the uploaded knowledge base,
- expose a backend API that a client app can call.

Because this is a medical assistant, the system should be treated as decision support rather than a replacement for professional care.

## Tech Stack

- Python 3.12+
- FastAPI
- Uvicorn
- LangChain ecosystem
- Groq chat models
- Optional retrieval and embedding backends such as Pinecone and Google GenAI embeddings, depending on how the assistant is configured

## Project Structure

```text
pc2/
├── main.py
├── pyproject.toml
├── README.md
├── client/
└── server/
	├── logger.py
	├── main.py
	├── requirements.txt
	├── middleware/
	│   └── exception_handlers.py
	└── modules/
		└── llm.py
```

## Setup

1. Create and activate a virtual environment.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install the backend dependencies.

```powershell
pip install -r server/requirements.txt
```

3. Set the environment variables required by your chosen model and retrieval providers.

Common examples include:

- `GROQ_API_KEY`
- `PINECONE_API_KEY`
- `PINECONE_INDEX_NAME`
- `GOOGLE_API_KEY`

Put them in a local `.env` file so they are loaded by `python-dotenv`, but do not commit that file.

## Running The Backend

Start the API with Uvicorn:

```powershell
uvicorn server.main:app --reload
```

If the application exposes additional routes later, document them in the same section so the frontend can call them consistently.

## Logging

The logger currently writes to a local log file and also streams messages to the console. Log files are ignored by Git so local runs do not pollute commits.

## Notes For Medical Use

- The assistant should surface sources where possible.
- Medical outputs should be reviewed carefully before being used in clinical settings.
- The system should avoid presenting itself as a substitute for a doctor, diagnosis, or emergency care.

## Contributing

- Keep secrets in local environment files only.
- Commit source code, prompts, and documentation that are needed to reproduce behavior.
- Do not commit generated artifacts, caches, logs, or virtual environments.
