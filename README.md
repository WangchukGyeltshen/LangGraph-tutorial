# LangGraph-tutorial

Minimal LangGraph + LangChain example that sends your prompt to Anthropic Claude and prints the reply.

## Requirements

- Python 3.13+
- An Anthropic API key (set as `ANTHROPIC_API_KEY`)

## Setup (Windows PowerShell)

```powershell
# From the project root
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install "langchain[anthropic]>=1.0.3" "langgraph>=1.0.2" "python-dotenv>=1.2.1" "ipykernel>=7.1.0" "langchain-ollama>=0.1.0"

# Configure environment (optional for local Ollama)
Copy-Item .env.example .env
# For local models, defaults will use Ollama at http://localhost:11434 and model llama3.1:8b
# You can change:
#   OLLAMA_BASE_URL=http://localhost:11434
#   OLLAMA_MODEL=llama3.1:8b
#   OLLAMA_TEMPERATURE=0.7
# If you switch to Anthropic cloud later, set:
#   ANTHROPIC_API_KEY=sk-ant-...

# Run
python .\main.py
```

When prompted, type your message and press Enter. The script will print Claude's response.
When using Ollama, it will reply from your local model instead of Claude.

## Troubleshooting

- For Anthropic (cloud) auth errors, ensure `.env` exists in the project root and `ANTHROPIC_API_KEY` is set.
- For Ollama, ensure the server is running (`ollama serve`) and the model is available (`ollama run llama3.1:8b`).
- If imports fail, confirm the virtual environment is activated and dependencies installed.
- To check the Python version, run `py --list` and pick a 3.13 entry for the venv.

### Anthropic error: credit balance too low (HTTP 400)

This means your Anthropic account has no credits. Options:

- Add credits or a paid plan in Anthropic billing.
- Switch providers (e.g., Groq for certain open models) and update the model init in `main.py`.
- Run a local model via Ollama or LM Studio and call it with an OpenAI-compatible endpoint.

The code now catches provider errors and prints a friendly message rather than crashing.

### Switch providers

- Local: keep `ChatOllama` and adjust `OLLAMA_*` variables in `.env`.
- Cloud: swap back to Anthropic by changing the model initialization in `main.py` to use LangChain's `init_chat_model("anthropic:...")` and set `ANTHROPIC_API_KEY`.

## Notes

This project uses `python-dotenv` to load environment variables from `.env` automatically.