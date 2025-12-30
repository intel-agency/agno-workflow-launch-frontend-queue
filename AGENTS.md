# AGENTS.md

This file provides guidance for AI coding agents working on this Agno workflow project.

## Project Overview

This is a UV-managed Python workspace for building AI agents, teams, and workflows using the Agno framework with Docker infrastructure. The main application code lives in `agent-infra-docker/`.

## Setup Commands

```sh
# Install dependencies (from workspace root)
uv sync

# Start the AgentOS infrastructure
cd agent-infra-docker
uv run ag infra up

# Stop the infrastructure
uv run ag infra down

# Alternative: use Docker Compose directly
docker compose up -d --build
docker compose down
```

## Environment Variables

Required environment variables:

```sh
export OPENAI_API_KEY="your-api-key"  # Required for default agents
```

Optional database configuration (defaults provided):

- `DB_USER` - PostgreSQL user (default: `ai`)
- `DB_PASSWORD` - PostgreSQL password (default: `ai`)
- `DB_NAME` - PostgreSQL database name (default: `ai`)

## Project Structure

```
agno-workflow-launch-frontend-queue/
├── agent-infra-docker/          # Main Agno infrastructure
│   ├── agents/                  # Agent definitions
│   ├── teams/                   # Multi-agent team definitions
│   ├── workflows/               # Workflow definitions
│   ├── app/                     # FastAPI AgentOS server
│   ├── db/                      # Database models and session
│   ├── tests/                   # Integration tests
│   ├── scripts/                 # Helper scripts
│   ├── compose.yaml             # Docker Compose config
│   └── Dockerfile               # Production container
├── main.py                      # Workspace entry point
├── pyproject.toml               # Workspace dependencies
└── uv.lock                      # Locked dependencies
```

## Code Style

- Python 3.12+ required at workspace level, 3.11+ for infrastructure
- Line length: 120 characters
- Use `ruff` for linting and formatting
- Use `mypy` for type checking with strict settings
- Follow Agno patterns for agent/team/workflow definitions

### Linting and Formatting

```sh
cd agent-infra-docker
uv run ruff check .
uv run ruff format .
uv run mypy .
```

## Testing

```sh
# Start services first
cd agent-infra-docker
docker compose up -d

# Run tests
uv run pytest tests/

# Run with coverage
uv run pytest tests/ --cov=app --cov-report=term-missing

# Stop services
docker compose down
```

Test markers available:

- `@pytest.mark.slow` - Slow tests
- `@pytest.mark.integration` - Integration tests
- `@pytest.mark.docker` - Docker-specific tests
- `@pytest.mark.database` - Database-specific tests

## Creating New Agents

1. Create a new file in `agent-infra-docker/agents/`
2. Follow the pattern in `web_agent.py`:

```python
from agno.agent import Agent
from agno.models.openai import OpenAIChat
from app.models import OPENAI_MODEL_ID
from db.session import get_postgres_db

my_agent = Agent(
    id="my-agent-id",
    name="My Agent",
    model=OpenAIChat(id=OPENAI_MODEL_ID),
    tools=[...],
    description="...",
    instructions="...",
    db=get_postgres_db(),
    markdown=True,
)
```

3. Register the agent in `agent-infra-docker/agents/__init__.py`

## Creating New Teams

1. Create a new file in `agent-infra-docker/teams/`
2. Define member agents and team coordination logic
3. Register in `agent-infra-docker/teams/__init__.py`

## Creating New Workflows

1. Create a new file in `agent-infra-docker/workflows/`
2. Define workflow steps and agent interactions
3. Register in `agent-infra-docker/workflows/__init__.py`

## Dependency Management

### Workspace Dependencies

```sh
# Add to workspace root
uv add <package-name>
```

### Infrastructure Dependencies

```sh
cd agent-infra-docker

# Edit pyproject.toml, then regenerate requirements.txt
./scripts/generate_requirements.sh

# To upgrade all dependencies
./scripts/generate_requirements.sh upgrade

# Rebuild Docker images after changes
docker compose up -d --build
```

## Docker Commands

```sh
cd agent-infra-docker

# Build and start
docker compose up -d --build

# View logs
docker compose logs -f api
docker compose logs -f pgvector

# Execute commands in container
docker exec -it agent-infra-docker-api bash

# Load knowledge base
docker exec -it agent-infra-docker-agentos python -m agents.agno_assist

# Restart services
docker compose restart
```

## API Endpoints

When running, the AgentOS API is available at:

- API Root: `http://localhost:8080`
- API Docs: `http://localhost:8080/docs`
- OpenAPI Schema: `http://localhost:8080/openapi.json`

## Common Issues

### Database Connection Errors

Ensure PostgreSQL is running:

```sh
docker compose ps
docker compose logs pgvector
```

### Missing API Key

Set the `OPENAI_API_KEY` environment variable before starting:

```sh
export OPENAI_API_KEY="sk-..."
```

### Port Conflicts

Default ports are 8080 (API) and 5432 (PostgreSQL). If these are in use, modify `compose.yaml`.

## Security Considerations

- Never commit API keys or secrets
- Use environment variables for sensitive configuration
- The `.gitignore` excludes `.env` files and virtual environments
- Review agent instructions to prevent prompt injection vulnerabilities

## Resources

- [Agno Documentation](https://docs.agno.com)
- [AgentOS UI](https://os.agno.com)
- [Agno GitHub](https://github.com/agno-agi)
- [UV Documentation](https://docs.astral.sh/uv/)