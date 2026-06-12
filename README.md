# LangGraph Agent Workflows

A small hands-on project for learning how to build agent workflows with LangGraph.

This repo covers a basic chatbot workflow and a human-in-the-loop example using LangGraph’s state, nodes, edges, tool routing, and checkpointing.

## What is included

* Basic LangGraph chatbot
* State management with `StateGraph`
* Message history with `add_messages`
* Node and edge-based workflow control
* Tool routing with conditional edges
* Human-in-the-loop flow using `interrupt`
* Checkpointing and thread-based memory

## Project structure

```text
langgraph-agent-workflows/
├── 1-BasicChatbot/
│   ├── 1-basicchatbot.ipynb
│   └── 2-Humanintheloop.ipynb
├── main.py
├── requirements.txt
├── pyproject.toml
├── uv.lock
└── README.md
```

## Setup

```bash
git clone https://github.com/swethaa-ramesh/langgraph-agent-workflows.git
cd langgraph-agent-workflows
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the root folder:

```text
GROQ_API_KEY=your_groq_api_key_here
```

## How to run

Open the notebooks inside:

```text
1-BasicChatbot/
```

Start with:

```text
1-basicchatbot.ipynb
```

Then run:

```text
2-Humanintheloop.ipynb
```

## Notes

The `.env` file is ignored because it contains API keys.

This project is mainly for learning and experimenting with LangGraph agent workflows.
