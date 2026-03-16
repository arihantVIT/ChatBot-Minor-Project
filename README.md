# NovaChat 🤖

A locally-running AI chatbot built with **LangChain**, **Ollama (Llama 2)**, and **Streamlit**. Chat with an LLM entirely on your own machine — no API costs, no data leaving your device.

---

## Features

- 💬 Conversational chat UI with message history
- ⚡ Streaming word-by-word responses with a typing cursor effect
- 🦙 Powered by Llama 2 running locally via Ollama
- 🔗 LangChain tracing support via LangSmith
- 🔒 Fully local — your conversations stay on your machine

---

## Prerequisites

Make sure you have the following installed before running the app:

- Python 3.9+
- [Ollama](https://ollama.com/) with the Llama 2 model pulled
- pip packages (see below)

---

## Installation

**1. Clone the repository**
```bash
git clone https://github.com/your-username/novachat.git
cd novachat
```

**2. Install dependencies**
```bash
pip install streamlit langchain langchain-core langchain-ollama python-dotenv
```

**3. Pull the Llama 2 model via Ollama**
```bash
ollama pull llama2
```

**4. Set up environment variables**

Create a `.env` file in the project root:
```
LANGCHAIN_API_KEY=your_langsmith_api_key_here
```

> You can get a free LangSmith API key at [smith.langchain.com](https://smith.langchain.com). If you don't want tracing, you can remove the `LANGCHAIN_TRACING_V2` lines from the code.

---

## Usage

Start the Streamlit app:
```bash
streamlit run app.py
```

Then open your browser and go to `http://localhost:8501`.

Type your question in the chat box and press **Enter** — NovaChat will respond in real time.

---

## Project Structure

```
novachat/
├── app.py          # Main application file
├── .env            # Environment variables (do not commit this)
├── .gitignore
└── README.md
```

---

## How It Works

1. User types a message in the Streamlit chat input
2. The message is passed into a LangChain prompt template
3. The prompt is sent to Llama 2 running locally via Ollama
4. The response is streamed back word-by-word with a blinking cursor
5. The full conversation history is preserved across interactions using `st.session_state`

---

## Configuration

To swap out the model, change the `model` parameter in `app.py`:
```python
llm = OllamaLLM(model='llama2')  # Try 'mistral', 'gemma', 'phi3', etc.
```

Any model available via `ollama pull` can be used here.

---

## .gitignore

Make sure to add the following to your `.gitignore` to avoid committing secrets:
```
.env
__pycache__/
*.pyc
```

---

## License

MIT License — feel free to use and modify this project.
