# Basic Tutor Chatbot

Ask a question about Python fundamentals and inspect the lesson passages behind the answer. The sample lessons cover variables, collections, loops, conditionals, and functions.

## Web interface

![Basic Tutor Chatbot answering a Python for-loop question with its lesson source expanded](docs/chat-preview.png)

## Run locally

Requires Python 3.10 or newer. The default mode runs offline with Python's standard library.

```sh
python3 app.py
```

Open <http://127.0.0.1:8000> and try **How does a Python for loop work?**. You can also ask from the terminal.

```sh
python3 app.py --ask "How does a Python for loop work?"
```

Use `--port 8001` if port 8000 is occupied. The browser keeps the visible conversation for the current page. Each question is retrieved independently.

## Generate answers with Ollama

Install and start [Ollama](https://ollama.com/download), then pull a model and pass its name to the app.

```sh
ollama pull llama3.2:1b
python3 app.py --model llama3.2:1b
```

The app sends the question and up to three passages to Ollama on `127.0.0.1:11434`. It asks the model to ground answers in the passages and use numbered citations. The UI shows the original passages for checking. The default mode and the model-error fallback quote the top passage directly.

## Use your own sources

Add UTF-8 Markdown or plain text notes to `sources/`. Use Markdown headings to group each lesson by topic, then restart the app.

To use a different folder, run `python3 app.py --docs path/to/your/sources`.

## How retrieval works

`rag.py` splits sources by heading into overlapping chunks and ranks them by TF-IDF keyword similarity. Each citation shows the file and section. A question with no matching keywords gets a no-match response. Rephrase with terms from the source if keyword retrieval misses a synonym.
