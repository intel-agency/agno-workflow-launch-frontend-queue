# Agno Workflow Launch Frontend Queue

A UV-managed Python workspace for building and deploying Agno-based AI agents, teams, and workflows using Docker infrastructure.

## Overview

This workspace provides a complete development environment for creating AI-powered applications using the [Agno](https://docs.agno.com) framework. It includes:

- **UV Project Management** - Modern Python dependency and environment management
- **Agno Framework** - Core AI agent framework with infrastructure support
- **Docker Infrastructure** - Production-ready containerized deployment via `agent-infra-docker`

## Project Structure

```
agno-workflow-launch-frontend-queue/
├── agent-infra-docker/          # Agno Docker infrastructure template
│   ├── agents/                  # Pre-built AI agents
│   │   ├── agno_assist.py       # Agno documentation assistant
│   │   └── web_agent.py         # Web search agent
│   ├── teams/                   # Multi-agent teams
│   │   ├── multilingual_team.py # Language translation & cultural insights
│   │   └── reasoning_finance_team.py # Research & analysis team
│   ├── workflows/               # Automated workflows
│   │   ├── investment_workflow.py   # Investment strategy reports
│   │   └── research_workflow.py     # Comprehensive research reports
│   ├── app/                     # AgentOS FastAPI server
│   ├── db/                      # Database table definitions
│   ├── scripts/                 # Helper scripts
│   ├── tests/                   # Integration tests
│   ├── compose.yaml             # Docker Compose configuration
│   ├── Dockerfile               # Production container image
│   └── pyproject.toml           # Infrastructure dependencies
├── main.py                      # Main entry point
├── pyproject.toml               # Workspace dependencies
├── uv.lock                      # Locked dependencies
└── README.md                    # This file
```

## Prerequisites

- **Python 3.12+**
- **[UV](https://docs.astral.sh/uv/)** - Python package manager
- **[Docker Desktop](https://www.docker.com/products/docker-desktop)** - For running the infrastructure
- **OpenAI API Key** (or another supported model provider)

## Quick Start

### 1. Set Up Environment Variables

```sh
# Set your OpenAI API key (required for default agents)
export OPENAI_API_KEY="your-api-key-here"
```

### 2. Install Dependencies

Dependencies are already configured. To sync your environment:

```sh
uv sync
```

### 3. Start the AgentOS Infrastructure

Navigate to the infrastructure directory and start the services:

```sh
cd agent-infra-docker
uv run ag infra up
```

This starts:
- **AgentOS** - FastAPI server at [http://localhost:8000](http://localhost:8000)
- **PostgreSQL** - Database for sessions, knowledge, and memories at `localhost:5432`

### 4. Access the Application

- **API Documentation**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **AgentOS UI**: Connect at [https://os.agno.com](https://os.agno.com) using `http://localhost:8000` as the endpoint

### 5. Stop the Infrastructure

```sh
cd agent-infra-docker
uv run ag infra down
```

Or using Docker Compose directly:

```sh
cd agent-infra-docker
docker compose down
```

## Development

### Running with UV

All commands can be run through UV to ensure the correct environment:

```sh
# Run the main script
uv run python main.py

# Run Agno CLI commands
uv run ag infra up
uv run ag infra down
```

### Adding Dependencies

Add new dependencies to the workspace:

```sh
uv add <package-name>
```

For the infrastructure project, modify `agent-infra-docker/pyproject.toml` and regenerate requirements:

```sh
cd agent-infra-docker
./scripts/generate_requirements.sh
```

### Running Tests

```sh
cd agent-infra-docker
docker compose up -d
pytest tests/
docker compose down
```docker 

## Pre-built Components

### Agents

| Agent | Description |
|-------|-------------|
| **Agno Assist** | Answers questions about Agno and helps developers |
| **Web Search Agent** | Performs web searches based on user queries |

### Teams

| Team | Description |
|------|-------------|
| **Multilingual Team** | Translation and cultural insights across languages |
| **Reasoning Finance Team** | Research and financial analysis |

### Workflows

| Workflow | Description |
|----------|-------------|
| **Investment Workflow** | Generates comprehensive investment strategy reports |
| **Research Workflow** | Creates detailed research reports with summaries |

## Configuration

### Using Different Model Providers

The default configuration uses OpenAI models. To use a different provider:

1. Update the agent files in `agent-infra-docker/agents/`
2. Add required dependencies to `agent-infra-docker/pyproject.toml`
3. Regenerate requirements: `./scripts/generate_requirements.sh`
4. Set the appropriate API key environment variable

### Loading Knowledge Base

To load the knowledge base for agents:

```sh
docker exec -it agent-infra-docker-agentos python -m agents.agno_assist
```

## Production Deployment

The infrastructure is production-ready with Docker support. See `agent-infra-docker/README.md` for detailed deployment instructions including:

- Building production Docker images
- Deploying to cloud providers (AWS, GCP, Azure)
- Using PaaS platforms (Railway, Render, Heroku)
- Managed database configuration

## Resources

- **[Agno Documentation](https://docs.agno.com)** - Official framework documentation
- **[AgentOS UI](https://os.agno.com)** - Web interface for managing agents
- **[Agno Discord](https://agno.link/discord)** - Community support
- **[Agno GitHub](https://github.com/agno-agi)** - Source code and issues

## License

See individual project directories for license information.