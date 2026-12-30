# Local AI-Powered CRUD API
Working URL http://localhost:8000/docs#/default/get_note_notes_note_id_get
A local AI-powered REST API built using FastAPI, SQLite, SQLAlchemy and Ollama.

## Features

- Create, read, update and delete notes.
- Store data using SQLite.
- Generate AI answers using Ollama.
- Save AI questions and answers in database.
- Retrieve complete AI history.
- API documentation using Swagger UI.
- Automatic service management using systemd.

## Technologies Used

- Python
- FastAPI
- SQLite
- SQLAlchemy
- Ollama
- Llama 3.2 (1B)
- Linux / Ubuntu WSL
- systemd

## Project Structure

```text
local-ai-api/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   └── ai.py
├── .gitignore
├── README.md
└── requirements.txt
