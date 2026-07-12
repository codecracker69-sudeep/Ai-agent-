# 🤖 Simple AI Agent

A lightweight conversational AI agent built with **LangGraph** and **Groq**, powered by the **Llama 3.3 70B** model. Chat with an AI directly from your terminal.

## ✨ Features

- **Interactive CLI chat** — natural back-and-forth conversation in your terminal
- **LangGraph state management** — structured agent workflow using a compiled state graph
- **Groq-powered inference** — fast responses via the Groq API with Llama 3.3 70B Versatile

## 🛠️ Tech Stack

| Component   | Technology                  |
|-------------|-----------------------------|
| LLM         | Llama 3.3 70B (via Groq)   |
| Framework   | LangGraph                   |
| LLM Client  | LangChain-Groq              |
| Language     | Python                     |

## 📦 Prerequisites

- Python 3.9+
- A [Groq API key](https://console.groq.com/)

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/simple-ai-agent.git
cd simple-ai-agent
```

### 2. Install dependencies

```bash
pip install langchain-groq langgraph
```

### 3. Configure your API key

Open `simple_ai_agent.py` and replace the `GROQ_API_KEY` value with your own key:

```python
GROQ_API_KEY = "your-groq-api-key-here"
```

> **Tip:** For better security, consider using environment variables instead of hardcoding your key.

### 4. Run the agent

```bash
python simple_ai_agent.py
```

## 💬 Usage

Once running, simply type your messages and press Enter:

```
Simple AI Agent
Type 'exit' to quit.

You: What is the capital of France?

AI: The capital of France is Paris.

You: exit
```

Type `exit` or press `Ctrl+C` to quit.

## 📁 Project Structure

```
simple-ai-agent/
├── simple_ai_agent.py   # Main agent script
├── src/                 # Source modules (extensible)
└── README.md            # This file
```

## 🔧 Configuration

You can adjust the model behavior by modifying these parameters in `simple_ai_agent.py`:

| Parameter     | Default                    | Description                        |
|---------------|----------------------------|------------------------------------|
| `model`       | `llama-3.3-70b-versatile`  | The Groq-hosted LLM to use       |
| `temperature` | `0.7`                      | Controls response randomness (0–1)|

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
