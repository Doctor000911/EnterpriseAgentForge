# EnterpriseAgentForge

> Enterprise-oriented **multi-AI agent platform** — LangGraph agents, FastAPI backend, Streamlit UI, Docker & Jenkins CI/CD.

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Latest-purple.svg)](https://langchain-ai.github.io/langgraph/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Latest-009688.svg)](https://fastapi.tiangolo.com)
[![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B.svg)](https://streamlit.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Repository:** [https://github.com/Doctor000911/EnterpriseAgentForge](https://github.com/Doctor000911/EnterpriseAgentForge)

## Overview

EnterpriseAgentForge packages a full stack for multi-agent systems:

| Layer | Technology |
|-------|------------|
| LLM | Groq (Llama 3.x) |
| Search | Tavily |
| Agent framework | LangGraph + LangChain |
| Backend API | FastAPI |
| Frontend | Streamlit |
| Containers | Docker |
| CI/CD | Jenkins |
| Quality | SonarQube-ready structure |
| Cloud target | AWS ECS Fargate |

## Architecture

```text
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Streamlit  │────▶│   FastAPI    │────▶│  LangGraph      │
│  Frontend   │     │   Backend    │     │  Multi-Agents   │
└─────────────┘     └──────────────┘     └────────┬────────┘
                                                   │
                              ┌────────────────────┼────────────────────┐
                              ▼                    ▼                    ▼
                        Search Agent         Reasoning Agent      Answer Agent
                              │                    │                    │
                              └────────────────────┴────────────────────┘
                                                   │
                                              Tavily / Groq
```

## Project Layout

```text
EnterpriseAgentForge/
├── app/                          # Main application
│   ├── backend/api.py            # FastAPI routes
│   ├── frontend/ui.py            # Streamlit UI
│   ├── core/ai_agent.py          # ReAct agent factory
│   ├── config/settings.py
│   ├── common/                   # logger, exceptions
│   └── main.py                   # launches backend + frontend
├── multi-ai-agent/               # Alternate multi-agent package
│   ├── agents/                   # search / reasoning / answer
│   ├── graph/agent_graph.py
│   ├── api/ · ui/ · docker/ · jenkins/
├── Multi_Agent_streamlit_app.py  # Standalone Streamlit entry
├── Dockerfile
├── Jenkinsfile
├── requirements.txt
└── tech_stack.txt
```

## Quick Start

### 1. Environment

```bash
git clone https://github.com/Doctor000911/EnterpriseAgentForge.git
cd EnterpriseAgentForge

python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cp multi-ai-agent/.env.example .env
# Set:
#   GROQ_API_KEY=...
#   TAVILY_API_KEY=...
```

### 2. Run (combined)

```bash
python app/main.py
# starts FastAPI on :9999 and Streamlit UI
```

### 3. Or run layers separately

```bash
# Backend
uvicorn app.backend.api:app --host 127.0.0.1 --port 9999

# Frontend
streamlit run app/frontend/ui.py
# or
streamlit run Multi_Agent_streamlit_app.py
```

### 4. Docker

```bash
docker build -t enterprise-agent-forge .
docker run -p 8501:8501 -p 9999:9999 --env-file .env enterprise-agent-forge
```

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `GROQ_API_KEY` | Yes | Groq API key for Llama models |
| `TAVILY_API_KEY` | Yes (if search enabled) | Web search |

Allowed models (see `app/config/settings.py`):

- `llama-3.3-70b-versatile`
- `llama-3.1-8b-instant`
- `mixtral-8x7b-32768`

## CI/CD

- `Jenkinsfile` — pipeline for build / test / deploy
- `custom_jenkins/Dockerfile` — Jenkins agent image
- Designed for AWS ECS Fargate deployment

## License

MIT © [Doctor000911](https://github.com/Doctor000911)

---

**EnterpriseAgentForge** — Multi-agent systems from laptop to production pipeline.
