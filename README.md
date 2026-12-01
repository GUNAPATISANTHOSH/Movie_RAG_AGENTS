# Movie PDF RAG Agent — Terminal Only

A Python/LangChain tool-using RAG agent that searches a selected movie PDF and saves its chat history in SQLite. **No web UI or server.**

## Setup (Windows / VS Code terminal)

Use **Python 3.11 or 3.12** (recommended for easier ML package installation).

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env` and replace `replace_with_your_key` with your Groq API key:

```powershell
copy .env.example .env
```

Get a key at https://console.groq.com/keys . Do not share or commit `.env`.

## Run

```powershell
python agent.py
```

A file picker opens to select a movie PDF. If the dialog cannot open, enter the full file path in the terminal. You can also pass a PDF path directly:

```powershell
python agent.py "C:\path\to\movies.pdf"
```

Ask about the selected PDF. Follow-up questions can refer to previous turns. Commands:

- `/history` — show saved conversation history.
- `/clear` — delete saved history for the selected PDF.
- `/exit` — quit (history persists).

## Data storage

- `data/chroma/<pdf-hash>`: indexed PDF passages, for fast repeat use.
- `data/conversations.sqlite3`: saved user/assistant messages, grouped by exact PDF content.

## Notes

- Embeddings are generated locally using `all-MiniLM-L6-v2`. The model downloads on first use and requires sufficient memory/storage.
- LLM answers use Groq and therefore require an API key and internet connection. Relevant retrieved PDF passages are sent to Groq.
- PDF must contain extractable text; scanned/image-only PDFs require OCR (not included).
- The agent retrieves top relevant passages, not necessarily the entire PDF at once. Answers may be incomplete; page references support checking.
- This is a small local project, not hardened for production. Never upload confidential PDFs to remote APIs without permission.
"# Movie_RAG_AGENTS" 
