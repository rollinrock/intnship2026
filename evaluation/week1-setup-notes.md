# Week 1 — Environment Setup Notes

## Environment
- OS: macOS (Apple M5)
- Python: 3.12.13 (/opt/homebrew/bin/python3.12)
- Ollama: 0.40.25
- Model: qwen3.5:0.8b
- Git: (version)

## Commands run
- python3.12 -m venv .venv
- source .venv/bin/activate
- pip install -r requirements.txt
- ollama serve
- ollama pull qwen3.5:0.8b
- streamlit run app.py

## Problems & fixes
1. ModuleNotFoundError: No module named 'streamlit' — ran python3 app.py instead of streamlit run app.py.
2. TypeError: 'function' object is not subscriptable — Python 3.14 incompatible with langchain 0.3.x. Fixed by installing Python 3.12 via Homebrew and rebuilding the venv: rm -rf .venv && python3.12 -m venv .venv.
3. ollama pull qwen3.5:0.8b → 412 "requires a newer version of Ollama". Fixed by brew upgrade ollama (0.21.0 → 0.40.25) and restarting ollama serve.
4. App returned 404 model not found — the model wasn't pulled; ran ollama pull qwen3.5:0.8b after upgrading Ollama.
