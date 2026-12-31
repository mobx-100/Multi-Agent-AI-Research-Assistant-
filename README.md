# LangGraph Research Assistant

A multi-agent research assistant built with **LangGraph, LangChain, Groq, and Tavily** that generates analyst personas, conducts parallel research interviews, and synthesizes findings into a structured research report.

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Orchestration-1C3C3C)
![Groq](https://img.shields.io/badge/Groq-LLM%20Inference-F55036)
![Tavily](https://img.shields.io/badge/Tavily-Web%20Search-0EA5E9)
![LangSmith](https://img.shields.io/badge/LangSmith-Tracing-1C3C3C)

## Workflow

![LangGraph Research Assistant Workflow](<screenshots/Screenshot 2026-09-08 101749.png>)

## Features

- **Analyst Generation:** Creates multiple analyst personas with distinct research perspectives using structured outputs.
- **Human-in-the-Loop:** Allows users to review and refine analyst personas before research begins.
- **Parallel Research:** Conducts independent interviews through LangGraph subgraphs.
- **Web Search:** Uses Tavily to retrieve relevant information and source references.
- **Report Generation:** Synthesizes interview findings into a structured Markdown report.
- **Tracing:** Supports LangSmith for monitoring and debugging workflow execution.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core language |
| LangGraph | Agent orchestration |
| LangChain | LLM integration |
| Groq (GPT-OSS 20B) | LLM inference |
| Tavily | Web search |
| Pydantic | Structured outputs |
| LangSmith | Tracing and debugging |
| uv | Dependency management |

## Project Structure

```text
├── src/
│   ├── __init__.py
│   ├── agent.py
│   ├── answering_questions.py
│   ├── deep_agent.py
│   └── utils/
│       ├── __init__.py
│       ├── models.py
│       ├── nodes.py
│       ├── edges.py
│       ├── objects.py
│       ├── prompts.py
│       ├── states.py
│       └── tools.py
├── screenshots/
├── main.py
├── langgraph.json
├── pyproject.toml
├── uv.lock
└── README.md
```

## Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/mobx-100/Multi-Agent-AI-Research-Assistant-.git
cd Multi-Agent-AI-Research-Assistant-
```

**2. Install dependencies**

```bash
pip install uv
uv sync
```

**3. Configure environment variables**

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key

# Optional: LangSmith tracing
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your_langsmith_api_key
```

**4. Start LangGraph Studio**

```bash
uv run langgraph dev
```

Open the Studio URL displayed in your terminal to inspect and execute the registered graphs.

## Example Input

Run the `deep_agent` graph with:

```json
{
  "topic": "Impact of AI agents on software engineering",
  "max_analysts": 3
}
```

The workflow generates analyst personas, conducts parallel interviews, performs web research, and produces a consolidated research report.

## License

MIT

