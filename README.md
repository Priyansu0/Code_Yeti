# CodeYeti

CodeYeti helps learners understand, search, run, summarise and debug code. It is a Streamlit app that uses a local language model through [Ollama](https://ollama.com), so your code is not sent to a cloud AI service.

## Features

| Tab | What it does |
|---|---|
| **Search Code** | Upload `.py`, `.txt` or `.md` files and ask questions about them. Relevant parts are found with ChromaDB. |
| **Run Code** | Run short Python snippets, or only check their syntax |
| **Explain Code** | Get an explanation of a piece of code |
| **Debug Assistant** | Run code that fails and get an explanation and a suggested fix |
| **Project Summary** | Summarise a piece of code or several files |

## Requirements

- Python 3.11
- [Ollama](https://ollama.com/download), installed and running

## Quick start

```bash
git clone https://github.com/Priyansu0/Code_Yeti.git
cd Code_Yeti
python3.11 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install ollama "streamlit>=1.52.1" chromadb requests
```

Download the default model. Skip `ollama serve` if Ollama is already running.

```bash
ollama serve                       # in a separate terminal
ollama pull qwen2.5:latest
```

Start the app:

```bash
streamlit run app.py --server.address 127.0.0.1 --server.port 8501
```

Open http://127.0.0.1:8501. The sidebar shows whether Ollama is connected and the model is available. ChromaDB downloads a small embedding model the first time you index a file.

## Running code safely

The Run Code tab is made for learning exercises. It blocks risky operations such as `os` and `subprocess`, limits the built-in functions and stops waiting after 30 seconds. **It is not a full sandbox**, so:

- only run code you trust;
- keep `--server.address 127.0.0.1` in the start command. Without it, the project's settings make the app reachable from other devices on your network.

`import` statements do not work in this tab. These modules are already loaded and can be used directly: `math`, `random`, `datetime`, `json`, `collections`, `itertools`, `functools`, `re`, `string` and `statistics`.

```python
print(math.sqrt(9))   # works without "import math"
```

## Use it from Python

```python
from codeyeti.agents.explainer import CodeExplainer

explainer = CodeExplainer()
result = explainer.explain("print('Hello, CodeYeti!')")
print(result["explanation"])
```

## Configuration

Settings are in [`codeyeti/config/settings.py`](codeyeti/config/settings.py).

| Setting | Default |
|---|---|
| `llm_model` | `qwen2.5:latest` |
| `chroma_persist_dir` | `./chroma_db` |
| `chunk_size` / `chunk_overlap` | 1000 / 100 |
| `top_k_results` | 5 |
| `execution_timeout` | 30 seconds |

## Project structure

```text
app.py             Streamlit app (start here)
codeyeti/
├── agents/        Code explanation and debugging
├── config/        Settings
├── rag/           File loading, chunking, embeddings and retrieval
├── runner/        Restricted Python execution
├── summarizer/    Code and project summaries
├── ui/            Layout and styling
└── utils/         Shared helpers
```
