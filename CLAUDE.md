# CLAUDE.md - AI Assistant Guide for OpenHands

**Version:** 0.41.0
**Last Updated:** 2025-11-17
**Purpose:** Guide for AI assistants (like Claude) working with the OpenHands codebase

---

## Table of Contents

1. [Quick Start for AI Assistants](#quick-start-for-ai-assistants)
2. [Repository Overview](#repository-overview)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Architecture Patterns](#architecture-patterns)
9. [Debugging Guide](#debugging-guide)
10. [Contributing Guidelines](#contributing-guidelines)
11. [Important Files Reference](#important-files-reference)

---

## Quick Start for AI Assistants

### What is OpenHands?

OpenHands is an AI-powered software development agent platform that enables autonomous code development, command execution, web browsing, and API interactions. You're essentially helping build a platform that does what you do!

### First Steps

When working with this codebase:

1. **Understand the request context**: Is it frontend (React), backend (Python), runtime, or agent-related?
2. **Check existing patterns**: Search for similar implementations before creating new ones
3. **Follow conventions**: This project has strict linting (ruff, mypy, eslint, prettier)
4. **Test thoroughly**: All changes should include tests
5. **Document changes**: Update READMEs and docstrings

### Key Directories at a Glance

```
openhands/          # Backend Python code
  agenthub/         # Agent implementations
  controller/       # Agent execution control
  runtime/          # Sandboxed execution environments
  server/           # FastAPI web server
  llm/              # LLM integration layer

frontend/           # React TypeScript UI

evaluation/         # Benchmarking framework

microagents/        # Domain knowledge bases

tests/              # Test suites
```

---

## Repository Overview

### Technology Stack

**Backend:**
- Python 3.12+ with Poetry
- FastAPI + Uvicorn
- LiteLLM (multi-provider LLM support)
- Socket.IO, WebSockets, SSE
- Docker SDK
- Redis, Minio (storage)

**Frontend:**
- React 19.1.0 + TypeScript
- React Router 7
- Redux Toolkit + TanStack Query
- Monaco Editor (code editor)
- xterm.js (terminal)
- TailwindCSS + HeroUI
- Vite (build)

**Testing:**
- Backend: pytest
- Frontend: Vitest + Playwright
- E2E: Custom evaluation framework

### Architecture Philosophy

OpenHands follows an **event-driven architecture**:

1. **Events** flow through an `EventStream`
2. **Actions** (from agents/users) trigger operations
3. **Observations** (from runtime) provide feedback
4. **Agents** process observations and generate new actions
5. **Runtime** executes actions in sandboxed environments

This creates a loop: Agent → Action → Runtime → Observation → Agent

---

## Codebase Structure

### Backend (`/openhands/`)

#### Core Modules

**`agenthub/`** - Agent Implementations
- `codeact_agent/` - Primary coding agent (most capable)
- `browsing_agent/` - Web interaction specialist
- `readonly_agent/` - Safe file operations only
- `visualbrowsing_agent/` - Visual web navigation
- `dummy_agent/` - Testing purposes

**Key files:**
- `agenthub/<agent>/agent.py` - Main agent logic
- `agenthub/<agent>/prompts/` - System prompts (Jinja2 templates)
- `agenthub/<agent>/action_parser.py` - Parse LLM output into actions

**`controller/`** - Agent Control Loop
- `agent_controller.py` - Main control loop (⚠️ 6 TODOs)
- `agent.py` - Base agent class
- `state/` - State management (State, TrajectoryState, etc.)
- `stuck.py` - Detects infinite loops/stuck agents

**`runtime/`** - Execution Environments
- `base.py` - Runtime interface (inherit to add new runtime)
- `action_execution_server.py` - Executes actions in sandbox
- `impl/docker/` - Default Docker runtime
- `impl/e2b/` - E2B cloud sandbox
- `impl/modal/` - Modal serverless
- `impl/remote/` - Remote execution
- `impl/local/` - Local execution (dev only)
- `plugins/` - Runtime extensions (Jupyter, Agent Skills, VSCode)
- `browser/` - Web browsing via BrowserGym

**`server/`** - Web Server & API
- `listen.py` - FastAPI app and HTTP endpoints
- `listen_socket.py` - Socket.IO event handlers
- `session/session.py` - Session management
- `conversation_manager/` - Multi-session handling
- `routes/` - API route definitions
- `user_auth/` - Authentication logic

**`events/`** - Event System
- `action/` - All action types (CmdRunAction, FileEditAction, etc.)
- `observation/` - All observation types (CmdOutputObservation, etc.)
- `stream.py` - EventStream implementation
- `event_store.py` - Event persistence

**`llm/`** - LLM Integration
- `llm.py` - Main LLM class wrapping LiteLLM
- `async_llm.py` - Async LLM operations
- `fn_call_converter.py` - Function calling format conversion
- `metrics.py` - Track LLM usage/costs

**`memory/`** - Agent Memory
- `conversation_memory.py` - Long-term conversation memory
- Condense and store important context

**`storage/`** - Data Persistence
- `local.py` - Local filesystem storage
- `s3.py` - AWS S3 storage
- `google_cloud.py` - GCP storage
- `conversation/` - Conversation data storage

**`integrations/`** - External Services
- `github/` - GitHub API integration
- `gitlab/` - GitLab API integration

**`mcp/`** - Model Context Protocol
- Integration with FastMCP and MCPM
- MCP server management

**`cli/`** - Command Line Interface
- `main.py` - CLI entry point (⚠️ 3 TODOs)
- `tui.py` - Text UI (⚠️ 2 TODOs)
- `commands.py` - CLI commands (⚠️ 1 TODO)

### Frontend (`/frontend/`)

#### Directory Structure

```
frontend/
├── src/
│   ├── components/      # Reusable React components
│   ├── routes/          # React Router 7 routes
│   ├── services/        # API clients and services
│   ├── state/           # Redux store and slices
│   ├── hooks/           # Custom React hooks
│   ├── utils/           # Utility functions
│   ├── types/           # TypeScript type definitions
│   └── i18n/            # Internationalization
├── public/              # Static assets
└── __tests__/           # Test files
```

#### Key Frontend Files

- `src/routes/_app.tsx` - Main app layout
- `src/services/chatService.ts` - Backend API client
- `src/state/chatSlice.ts` - Chat state management
- `src/components/chat/ChatInterface.tsx` - Main chat UI
- `src/components/terminal/Terminal.tsx` - Terminal component
- `src/components/editor/CodeEditor.tsx` - Monaco editor wrapper

### Evaluation (`/evaluation/`)

Contains 28+ benchmark frameworks:
- `benchmarks/swe_bench/` - Software engineering benchmark
- `benchmarks/webarena/` - Web browsing tasks
- Each benchmark has `run_infer.py` and `eval_infer.py`

### Microagents (`/microagents/`)

Domain-specific knowledge files:
- `github.md` - GitHub workflow knowledge
- `docker.md` - Docker best practices
- `security.md` - Security guidelines
- Agents can load these for specialized tasks

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Install dependencies
make build

# 2. Configure LLM
make setup-config

# 3. Run full application
make run

# Or run separately:
make start-backend  # Port 3000
make start-frontend # Port 3001
```

### Making Changes

#### Backend Changes

1. **Modify Python code** in `/openhands/`
2. **Add/update tests** in `/tests/unit/` or `/tests/integration/`
3. **Run linting:**
   ```bash
   poetry run ruff check openhands/
   poetry run mypy openhands/
   ```
4. **Run tests:**
   ```bash
   poetry run pytest tests/unit/test_*.py
   ```
5. **Test manually** with `make start-backend`

#### Frontend Changes

1. **Modify TypeScript/React** in `/frontend/src/`
2. **Add/update tests** in `/frontend/__tests__/`
3. **Run linting:**
   ```bash
   cd frontend
   npm run lint
   ```
4. **Run tests:**
   ```bash
   npm test
   ```
5. **Test manually** with `npm run dev`

#### Full Stack Testing

```bash
# Terminal 1: Backend
make start-backend

# Terminal 2: Frontend
cd frontend && npm run dev

# Terminal 3: Run tests
poetry run pytest tests/integration/
```

### Adding Dependencies

**Python:**
```bash
# Add to pyproject.toml
poetry add <package>

# Update lock file
poetry lock --no-update
```

**Node:**
```bash
cd frontend
npm install <package>
```

---

## Code Conventions

### Python Style

**Formatting:**
- Use **ruff** for linting and formatting
- Line length: 100 characters (configured in pyproject.toml)
- Import order: standard library, third-party, local
- Type hints required for all public functions

**Example:**
```python
from typing import Optional

from fastapi import HTTPException

from openhands.core.logger import openhands_logger as logger


def process_event(
    event_id: str,
    user_id: Optional[str] = None,
    timeout: int = 30
) -> dict[str, str]:
    """Process an event with optional user context.

    Args:
        event_id: Unique event identifier
        user_id: Optional user identifier
        timeout: Timeout in seconds (default: 30)

    Returns:
        Dictionary with processing results

    Raises:
        HTTPException: If event processing fails
    """
    if not event_id:
        raise ValueError("event_id is required")

    logger.info(f"Processing event {event_id}", extra={"user_id": user_id})
    # Implementation...
    return {"status": "success"}
```

**Key Patterns:**
- Use `openhands_logger` for logging, never `print()`
- Use f-strings for string formatting
- Prefer `pathlib.Path` over string paths
- Use context managers for file operations
- Type hint return values and parameters

### TypeScript/React Style

**Formatting:**
- Use **eslint** + **prettier**
- 2-space indentation
- Prefer functional components with hooks
- Use TypeScript strict mode

**Example:**
```typescript
import { useState, useEffect } from "react";
import { useTranslation } from "react-i18next";

interface ChatMessageProps {
  message: string;
  sender: "user" | "agent";
  timestamp: Date;
}

export function ChatMessage({ message, sender, timestamp }: ChatMessageProps) {
  const { t } = useTranslation();
  const [isExpanded, setIsExpanded] = useState(false);

  useEffect(() => {
    // Side effects here
  }, [message]);

  return (
    <div className={`chat-message ${sender}`}>
      <p>{message}</p>
      <span className="timestamp">{timestamp.toLocaleString()}</span>
    </div>
  );
}
```

**Key Patterns:**
- Export components with `export function ComponentName`
- Use hooks (useState, useEffect, custom hooks)
- i18n for all user-facing strings: `t('key')`
- TailwindCSS for styling
- Redux Toolkit for global state
- TanStack Query for server state

### Naming Conventions

**Python:**
- Classes: `PascalCase` (e.g., `AgentController`)
- Functions/methods: `snake_case` (e.g., `process_event`)
- Constants: `UPPER_SNAKE_CASE` (e.g., `MAX_RETRIES`)
- Private: `_leading_underscore`
- Files: `snake_case.py`

**TypeScript:**
- Components: `PascalCase` (e.g., `ChatInterface.tsx`)
- Functions: `camelCase` (e.g., `processMessage`)
- Constants: `UPPER_SNAKE_CASE`
- Types/Interfaces: `PascalCase`
- Files: `camelCase.ts` or `PascalCase.tsx` for components

### Git Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting, no code change
- `refactor`: Code change, no feature/fix
- `perf`: Performance improvement
- `test`: Add/update tests
- `build`: Build system/dependencies
- `ci`: CI configuration
- `chore`: Other changes

**Examples:**
```
feat(agent): add support for multi-step reasoning
fix(runtime): resolve Docker container cleanup issue
docs(readme): update installation instructions
refactor(llm): simplify token counting logic
test(controller): add unit tests for state management
```

---

## Testing Guidelines

### Backend Testing

**Unit Tests** (`/tests/unit/`)
```python
import pytest
from openhands.controller.agent_controller import AgentController


def test_agent_controller_initialization():
    """Test that AgentController initializes correctly."""
    controller = AgentController(agent_config={})
    assert controller is not None
    assert controller.state is not None


@pytest.mark.asyncio
async def test_agent_controller_step():
    """Test a single agent step execution."""
    controller = AgentController(agent_config={})
    result = await controller.step()
    assert result.success is True
```

**Integration Tests** (`/evaluation/integration_tests/`)
- Test full workflows
- Use real runtime environments
- May use actual LLMs or mocks

### Frontend Testing

**Component Tests** (`/frontend/__tests__/`)
```typescript
import { render, screen } from "@testing-library/react";
import { ChatMessage } from "../src/components/ChatMessage";

describe("ChatMessage", () => {
  it("renders message text", () => {
    render(
      <ChatMessage
        message="Hello"
        sender="user"
        timestamp={new Date()}
      />
    );
    expect(screen.getByText("Hello")).toBeInTheDocument();
  });
});
```

**E2E Tests** (`/frontend/__tests__/e2e/`)
```typescript
import { test, expect } from "@playwright/test";

test("user can send a message", async ({ page }) => {
  await page.goto("http://localhost:3001");
  await page.fill('input[name="message"]', "Hello OpenHands");
  await page.click('button[type="submit"]');
  await expect(page.locator(".chat-message")).toContainText("Hello OpenHands");
});
```

### Running Tests

```bash
# Backend unit tests
poetry run pytest tests/unit/

# Backend integration tests
poetry run pytest tests/integration/

# Frontend tests
cd frontend
npm test

# Frontend E2E
npm run test:e2e

# With coverage
npm run test:coverage
```

---

## Common Tasks

### Adding a New Agent

1. **Create agent directory:**
   ```bash
   mkdir -p openhands/agenthub/my_agent/prompts
   ```

2. **Implement agent class:**
   ```python
   # openhands/agenthub/my_agent/agent.py
   from openhands.controller.agent import Agent
   from openhands.core.message import Message

   class MyAgent(Agent):
       """My custom agent."""

       VERSION = "1.0"

       def __init__(self, llm):
           super().__init__(llm)

       async def step(self, state) -> Action:
           """Execute one reasoning step."""
           # Implementation
           pass
   ```

3. **Add prompts:**
   ```jinja2
   {# openhands/agenthub/my_agent/prompts/system.j2 #}
   You are MyAgent, specialized in...

   Available actions:
   - action1: description
   - action2: description
   ```

4. **Register agent:**
   Update `openhands/agenthub/__init__.py`

5. **Add tests:**
   ```python
   # tests/unit/test_my_agent.py
   def test_my_agent():
       agent = MyAgent(llm=mock_llm)
       assert agent.VERSION == "1.0"
   ```

### Adding a New Runtime

1. **Create runtime class:**
   ```python
   # openhands/runtime/impl/my_runtime/my_runtime.py
   from openhands.runtime.base import Runtime

   class MyRuntime(Runtime):
       """Custom runtime implementation."""

       async def run_action(self, action: Action) -> Observation:
           """Execute an action."""
           # Implementation
           pass
   ```

2. **Implement required methods:**
   - `run_action()`
   - `connect()`
   - `close()`
   - `copy_to()` / `copy_from()`

3. **Add configuration:**
   Update `openhands/core/config.py`

4. **Document usage:**
   Add README in runtime directory

### Adding a New API Endpoint

1. **Define route:**
   ```python
   # openhands/server/routes/my_route.py
   from fastapi import APIRouter, HTTPException
   from pydantic import BaseModel

   router = APIRouter(prefix="/api/my-feature")

   class MyRequest(BaseModel):
       data: str

   @router.post("/process")
   async def process_data(request: MyRequest):
       """Process some data."""
       if not request.data:
           raise HTTPException(status_code=400, detail="data required")
       return {"result": "processed"}
   ```

2. **Register router:**
   ```python
   # openhands/server/listen.py
   from openhands.server.routes.my_route import router as my_router

   app.include_router(my_router)
   ```

3. **Add frontend client:**
   ```typescript
   // frontend/src/services/myService.ts
   export async function processData(data: string): Promise<string> {
     const response = await fetch("/api/my-feature/process", {
       method: "POST",
       headers: { "Content-Type": "application/json" },
       body: JSON.stringify({ data }),
     });
     const result = await response.json();
     return result.result;
   }
   ```

### Adding a New UI Component

1. **Create component:**
   ```typescript
   // frontend/src/components/MyComponent.tsx
   import React from "react";

   interface MyComponentProps {
     title: string;
     onAction: () => void;
   }

   export function MyComponent({ title, onAction }: MyComponentProps) {
     return (
       <div className="my-component">
         <h2>{title}</h2>
         <button onClick={onAction}>Do Something</button>
       </div>
     );
   }
   ```

2. **Add styles (if needed):**
   Use TailwindCSS classes or add to CSS file

3. **Add to Storybook (optional):**
   ```typescript
   // frontend/src/components/MyComponent.stories.tsx
   export default {
     title: "Components/MyComponent",
     component: MyComponent,
   };
   ```

4. **Write tests:**
   ```typescript
   // frontend/__tests__/MyComponent.test.tsx
   import { render, fireEvent } from "@testing-library/react";
   import { MyComponent } from "../src/components/MyComponent";

   test("calls onAction when button clicked", () => {
     const handleAction = jest.fn();
     const { getByText } = render(
       <MyComponent title="Test" onAction={handleAction} />
     );
     fireEvent.click(getByText("Do Something"));
     expect(handleAction).toHaveBeenCalled();
   });
   ```

---

## Architecture Patterns

### Event-Driven Architecture

**Event Flow:**
```
User Input → Action → EventStream → Runtime → Observation → EventStream → Agent → Action → ...
```

**Key Classes:**
- `Event`: Base class for all events
- `Action`: Events representing agent/user intent
  - `CmdRunAction`: Run shell command
  - `FileEditAction`: Edit file
  - `BrowseAction`: Browse web
  - `MessageAction`: Send message
- `Observation`: Events representing system state
  - `CmdOutputObservation`: Command output
  - `FileEditObservation`: File change result
  - `ErrorObservation`: Error occurred
- `EventStream`: Manages event flow and history

**Example:**
```python
from openhands.events.action import CmdRunAction
from openhands.events.stream import EventStream

# Create action
action = CmdRunAction(command="ls -la")

# Add to stream
stream = EventStream()
stream.add_event(action, EventSource.AGENT)

# Execute in runtime
observation = await runtime.run_action(action)

# Add observation to stream
stream.add_event(observation, EventSource.RUNTIME)
```

### Agent Control Loop

**Flow:**
```python
# Simplified agent control loop
while not is_stuck and not is_complete:
    # 1. Agent thinks (calls LLM)
    action = await agent.step(state)

    # 2. Action is recorded
    event_stream.add_event(action, EventSource.AGENT)

    # 3. Runtime executes action
    observation = await runtime.run_action(action)

    # 4. Observation is recorded
    event_stream.add_event(observation, EventSource.RUNTIME)

    # 5. Update state
    state.update(observation)

    # 6. Check if stuck or complete
    is_stuck = stuck_detector.is_stuck(state)
    is_complete = state.is_complete()
```

### Plugin System

**Runtime Plugins:**
- Extend runtime capabilities
- Examples: Jupyter, Agent Skills, VSCode
- Implement `RuntimePlugin` interface

**Example:**
```python
from openhands.runtime.plugins.plugin import RuntimePlugin

class MyPlugin(RuntimePlugin):
    """Custom runtime plugin."""

    def initialize(self, runtime):
        """Called when plugin is loaded."""
        # Setup code
        pass

    def on_action(self, action):
        """Called before action execution."""
        # Pre-processing
        pass

    def on_observation(self, observation):
        """Called after action execution."""
        # Post-processing
        pass
```

### LLM Integration Pattern

**Usage:**
```python
from openhands.llm.llm import LLM
from openhands.core.config import LLMConfig

# Configure LLM
config = LLMConfig(
    model="anthropic/claude-sonnet-4-20250514",
    api_key="...",
    temperature=0.7
)

# Create LLM instance
llm = LLM(config)

# Generate completion
messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Write a Python function to sort a list."}
]
response = await llm.completion(messages=messages)

# Access response
print(response.choices[0].message.content)
```

---

## Debugging Guide

### Backend Debugging

**Enable Debug Logging:**
```bash
export DEBUG=1
export LOG_LEVEL=DEBUG
make start-backend
```

**LLM Debugging:**
```bash
export DEBUG=1
# LLM prompts/responses saved to logs/llm/YYYY-MM-DD/
make start-backend
```

**Python Debugger:**
```python
# Add breakpoint in code
import pdb; pdb.set_trace()

# Or use ipdb for better experience
import ipdb; ipdb.set_trace()
```

**Logging Best Practices:**
```python
from openhands.core.logger import openhands_logger as logger

logger.debug("Detailed information for debugging")
logger.info("General information", extra={"user_id": user_id})
logger.warning("Warning message")
logger.error("Error occurred", exc_info=True)  # Includes traceback
```

### Frontend Debugging

**Browser DevTools:**
- Use React DevTools extension
- Redux DevTools for state inspection
- Network tab for API calls

**Console Logging:**
```typescript
console.log("Simple log");
console.debug("Debug info");
console.error("Error:", error);
console.table(data); // For arrays/objects
```

**React Error Boundaries:**
```typescript
import { ErrorBoundary } from "react-error-boundary";

function ErrorFallback({ error }) {
  return <div>Something went wrong: {error.message}</div>;
}

<ErrorBoundary FallbackComponent={ErrorFallback}>
  <MyComponent />
</ErrorBoundary>
```

### Common Issues

**Issue: Port already in use**
```bash
# Find process using port 3000
lsof -i :3000
kill -9 <PID>
```

**Issue: Docker container won't start**
```bash
# Check Docker daemon
docker ps

# View container logs
docker logs openhands-sandbox

# Clean up containers
docker system prune -a
```

**Issue: Frontend won't connect to backend**
- Check CORS settings in `openhands/server/listen.py`
- Verify backend is running on port 3000
- Check environment variables in frontend

**Issue: LLM rate limiting**
- Check `openhands/llm/llm.py` for retry logic
- Adjust `max_retries` and `retry_delay`
- Consider using different model/provider

---

## Contributing Guidelines

### Pull Request Process

1. **Fork and clone** the repository
2. **Create a branch**: `git checkout -b feat/my-feature`
3. **Make changes** following code conventions
4. **Add tests** for new functionality
5. **Run linting**: `make lint` or `npm run lint`
6. **Run tests**: `pytest` or `npm test`
7. **Commit changes**: Use conventional commit messages
8. **Push**: `git push origin feat/my-feature`
9. **Create PR**: Use PR template, link related issues

### PR Title Format

```
<type>(<scope>): <description>

Examples:
feat(agent): add reasoning trace output
fix(runtime): resolve container cleanup issue
docs(contributing): update PR guidelines
refactor(llm): simplify retry logic
```

### PR Review Criteria

**For Small Changes:**
- Code quality
- Test coverage
- Documentation updates
- CI passes

**For Agent Changes:**
1. **Accuracy**: Does it improve agent performance?
2. **Efficiency**: Is it faster/cheaper?
3. **Complexity**: Is the code maintainable?

Large changes may require:
- Benchmark evaluation on SWE-Bench
- Feature flag for gradual rollout
- Discussion in Slack #development channel

### Code Review Checklist

- [ ] Code follows style conventions
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No console.log/print() in production code
- [ ] Error handling implemented
- [ ] Type hints/types added
- [ ] Backwards compatible (or migration provided)
- [ ] No security vulnerabilities
- [ ] Performance considerations addressed

---

## Important Files Reference

### Configuration Files

**Backend:**
- `/pyproject.toml` - Python dependencies and tool config
- `/poetry.lock` - Locked dependency versions
- `/.python-version` - Python version specification
- `/openhands/core/config.py` - Runtime configuration classes

**Frontend:**
- `/frontend/package.json` - Node dependencies and scripts
- `/frontend/tsconfig.json` - TypeScript configuration
- `/frontend/vite.config.ts` - Vite build configuration
- `/frontend/tailwind.config.ts` - TailwindCSS configuration
- `/frontend/.eslintrc.json` - ESLint rules

**Development:**
- `/Makefile` - Build and development commands
- `/.pre-commit-config.yaml` - Pre-commit hooks
- `/.github/workflows/` - CI/CD pipelines
- `/docker-compose.yml` - Docker setup

### Key Documentation Files

- `/README.md` - Project overview
- `/Development.md` - Development setup guide
- `/CONTRIBUTING.md` - Contribution guidelines
- `/UPDATES.md` - Repository status report (this file's companion)
- `/CLAUDE.md` - This file!
- `/docs/DOC_STYLE_GUIDE.md` - Documentation standards

### Module READMEs

Each major module has a README:
- `/openhands/README.md` - Backend overview
- `/frontend/README.md` - Frontend overview
- `/evaluation/README.md` - Evaluation framework
- `/microagents/README.md` - Microagents system
- `/openhands/server/README.md` - Server API docs
- `/openhands/runtime/README.md` - Runtime documentation
- `/openhands/agenthub/README.md` - Agent implementations

### Critical Code Files

**Backend:**
- `/openhands/controller/agent_controller.py` - Main agent loop
- `/openhands/server/listen.py` - FastAPI server
- `/openhands/server/listen_socket.py` - Socket.IO handlers
- `/openhands/events/stream.py` - Event streaming
- `/openhands/llm/llm.py` - LLM integration
- `/openhands/runtime/action_execution_server.py` - Action executor

**Frontend:**
- `/frontend/src/routes/_app.tsx` - Main app layout
- `/frontend/src/services/chatService.ts` - Backend API client
- `/frontend/src/state/chatSlice.ts` - Chat state management
- `/frontend/src/components/chat/ChatInterface.tsx` - Main chat UI

---

## Quick Reference Commands

### Development

```bash
# Setup
make build                    # Install dependencies
make setup-config             # Configure LLM

# Run
make run                      # Run full stack
make start-backend            # Backend only (port 3000)
make start-frontend           # Frontend only (port 3001)

# Testing
poetry run pytest tests/unit/ # Backend unit tests
cd frontend && npm test       # Frontend tests

# Linting
poetry run ruff check .       # Python linting
cd frontend && npm run lint   # Frontend linting

# Docker
make docker-dev               # Run in Docker dev container
make docker-run               # Run in Docker (no dev tools)
```

### Useful Python Snippets

```python
# Get logger
from openhands.core.logger import openhands_logger as logger

# Load config
from openhands.core.config import load_app_config
config = load_app_config()

# Create LLM instance
from openhands.llm.llm import LLM
llm = LLM(config.llm)

# Create event stream
from openhands.events.stream import EventStream
stream = EventStream()

# Create runtime
from openhands.runtime.impl.docker import DockerRuntime
runtime = DockerRuntime(config.runtime)
```

### Useful Frontend Snippets

```typescript
// Use translation
import { useTranslation } from "react-i18next";
const { t } = useTranslation();

// Use Redux
import { useSelector, useDispatch } from "react-redux";
const messages = useSelector((state) => state.chat.messages);
const dispatch = useDispatch();

// API call with TanStack Query
import { useQuery } from "@tanstack/react-query";
const { data, isLoading } = useQuery({
  queryKey: ["messages"],
  queryFn: fetchMessages,
});
```

---

## Additional Resources

### Documentation
- **Main Docs**: https://docs.all-hands.dev
- **API Docs**: Generated from code (see `/openhands/server/README.md`)
- **Architecture**: See individual module READMEs

### Community
- **Slack**: https://join.slack.com/t/openhands-ai/shared_invite/zt-34zm4j0gj-Qz5kRHoca8DFCbqXPS~f_A
- **Discord**: https://discord.gg/ESHStjSjD4
- **GitHub**: https://github.com/All-Hands-AI/OpenHands

### Research
- **Paper**: https://arxiv.org/abs/2407.16741
- **Benchmarks**: https://docs.google.com/spreadsheets/d/1wOUdFCMyY6Nt0AIqF705KN4JKOWgeI4wUGUP60krXXs/edit

---

## Tips for AI Assistants

1. **Always search before creating**: Use `grep` or file search to find existing patterns
2. **Follow the existing style**: Match indentation, naming, and patterns in nearby code
3. **Test your changes**: Run relevant tests before claiming completion
4. **Update documentation**: If you change behavior, update READMEs and docstrings
5. **Check TODOs**: Address existing TODOs in files you're modifying
6. **Be mindful of dependencies**: Don't add unnecessary dependencies
7. **Think about error cases**: Add proper error handling and logging
8. **Consider backwards compatibility**: Don't break existing functionality
9. **Ask for clarification**: If requirements are unclear, ask before implementing
10. **Learn from the codebase**: The existing code is high-quality—study it!

### When Helping Users

- **Understand their goal**: Is it a bug fix, feature, or question?
- **Check recent changes**: Look at git log to understand context
- **Reference specific files and line numbers**: e.g., "See `openhands/server/listen.py:123`"
- **Provide complete solutions**: Include tests and documentation
- **Explain your reasoning**: Help users learn the codebase
- **Point to relevant docs**: Link to READMEs and guides

---

## Version History

- **0.41.0** (2025-11-17): Initial CLAUDE.md created with comprehensive codebase guide

---

**Happy coding! 🚀**

If you have questions or suggestions for improving this guide, please open an issue or PR on GitHub.
