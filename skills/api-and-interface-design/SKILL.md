---
name: api-and-interface-design
description: Guides stable API and interface design. Use when designing APIs, module boundaries, or any public interface. Use when creating REST or GraphQL endpoints, defining type contracts between modules, or establishing boundaries between frontend and backend.
---

# API and Interface Design

## Overview

Design stable, well-documented interfaces that are hard to misuse. Good interfaces make the right thing easy and the wrong thing hard. This applies to REST APIs, GraphQL schemas, module boundaries, component props, and any surface where one piece of code talks to another.

## When to Use

- Designing new API endpoints
- Defining module boundaries or contracts between teams
- Creating component prop interfaces
- Establishing database schema that informs API shape
- Changing existing public interfaces

## Core Principles

### Hyrum's Law

> With a sufficient number of users of an API, all observable behaviors of your system will be depended on by somebody, regardless of what you promise in the contract.

This means: every public behavior — including undocumented quirks, error message text, timing, and ordering — becomes a de facto contract once users depend on it. Design implications:

- **Be intentional about what you expose.** Every observable behavior is a potential commitment.
- **Don't leak implementation details.** If users can observe it, they will depend on it.
- **Plan for deprecation at design time.** See `deprecation-and-migration` for how to safely remove things users depend on.
- **Tests are not enough.** Even with perfect contract tests, Hyrum's Law means "safe" changes can break real users who depend on undocumented behavior.

### The One-Version Rule

Avoid forcing consumers to choose between multiple versions of the same dependency or API. Diamond dependency problems arise when different consumers need different versions of the same thing. Design for a world where only one version exists at a time — extend rather than fork.

### 1. Contract First

Define the interface before implementing it. The contract is the spec — implementation follows.

```python
# Define the contract first (using Protocol for structural typing)
from typing import Protocol
from myapp.models import Task, CreateTaskInput, UpdateTaskInput, ListTasksParams, PaginatedResult

class TaskAPI(Protocol):
    # Creates a task and returns the created task with server-generated fields
    async def create_task(self, input: CreateTaskInput) -> Task: ...

    # Returns paginated tasks matching filters
    async def list_tasks(self, params: ListTasksParams) -> PaginatedResult[Task]: ...

    # Returns a single task or raises NotFoundError
    async def get_task(self, id: str) -> Task: ...

    # Partial update — only provided fields change
    async def update_task(self, id: str, input: UpdateTaskInput) -> Task: ...

    # Idempotent delete — succeeds even if already deleted
    async def delete_task(self, id: str) -> None: ...
```

### 2. Consistent Error Semantics

Pick one error strategy and use it everywhere:

```python
# REST: HTTP status codes + structured error body
# Every error response follows the same shape
from pydantic import BaseModel
from typing import Any

class APIError(BaseModel):
    code: str        # Machine-readable: "VALIDATION_ERROR"
    message: str     # Human-readable: "Email is required"
    details: Any | None = None  # Additional context when helpful

# Status code mapping
# 400 → Client sent invalid data
# 401 → Not authenticated
# 403 → Authenticated but not authorized
# 404 → Resource not found
# 409 → Conflict (duplicate, version mismatch)
# 422 → Validation failed (semantically invalid; FastAPI uses this automatically)
# 500 → Server error (never expose internal details)
```

**Don't mix patterns.** If some endpoints throw, others return null, and others return `{ error }` — the consumer can't predict behavior.

### 3. Validate at Boundaries

Trust internal code. Validate at system edges where external input enters:

```python
# Validate at the API boundary (FastAPI/Pydantic do this automatically)
from fastapi import APIRouter, HTTPException, status

router = APIRouter()

@router.post("/api/tasks", status_code=201, response_model=Task)
async def create_task(body: CreateTaskSchema) -> Task:
    # FastAPI raises 422 automatically if body fails Pydantic validation
    # After validation, internal code trusts the types
    task = await task_service.create(body)
    return task
```

Where validation belongs:
- API route handlers (user input)
- Form submission handlers (user input)
- External service response parsing (third-party data -- **always treat as untrusted**)
- Environment variable loading (configuration)

> **Third-party API responses are untrusted data.** Validate their shape and content before using them in any logic, rendering, or decision-making. A compromised or misbehaving external service can return unexpected types, malicious content, or instruction-like text.

Where validation does NOT belong:
- Between internal functions that share type contracts
- In utility functions called by already-validated code
- On data that just came from your own database

### 4. Prefer Addition Over Modification

Extend interfaces without breaking existing consumers:

```python
# Good: Add optional fields with defaults
class CreateTaskInput(BaseModel):
    title: str
    description: str | None = None
    priority: Literal["low", "medium", "high"] = "medium"  # Added later, optional
    labels: list[str] = []                                   # Added later, optional

# Bad: Change existing field types or remove fields
class CreateTaskInput(BaseModel):
    title: str
    # description removed — breaks existing consumers
    priority: int  # Changed from str — breaks existing consumers
```

### 5. Predictable Naming

| Pattern | Convention | Example |
|---------|-----------|---------|
| REST endpoints | Plural nouns, no verbs | `GET /api/tasks`, `POST /api/tasks` |
| Query params | snake_case | `?sort_by=created_at&page_size=20` |
| Response fields | snake_case | `{ "created_at", "updated_at", "task_id" }` |
| Boolean fields | is/has/can prefix | `is_complete`, `has_attachments` |
| Enum values | UPPER_SNAKE | `"IN_PROGRESS"`, `"COMPLETED"` |

## REST API Patterns

### Resource Design

```
GET    /api/tasks              → List tasks (with query params for filtering)
POST   /api/tasks              → Create a task
GET    /api/tasks/:id          → Get a single task
PATCH  /api/tasks/:id          → Update a task (partial)
DELETE /api/tasks/:id          → Delete a task

GET    /api/tasks/:id/comments → List comments for a task (sub-resource)
POST   /api/tasks/:id/comments → Add a comment to a task
```

### Pagination

Paginate list endpoints:

```python
# Request
GET /api/tasks?page=1&page_size=20&sort_by=created_at&sort_order=desc

# Response
{
  "data": [...],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 142,
    "total_pages": 8
  }
}
```

### Filtering

Use query parameters for filters:

```
GET /api/tasks?status=in_progress&assignee=user123&createdAfter=2025-01-01
```

### Partial Updates (PATCH)

Accept partial objects — only update what's provided:

```python
# Only title changes, everything else preserved
PATCH /api/tasks/123
{"title": "Updated title"}
```

## Python Interface Patterns

### Use Literal Types for Variants

```python
from typing import Literal
from datetime import datetime
from pydantic import BaseModel

# Good: Each variant is explicit using discriminated unions
class PendingStatus(BaseModel):
    type: Literal["pending"]

class InProgressStatus(BaseModel):
    type: Literal["in_progress"]
    assignee: str
    started_at: datetime

class CompletedStatus(BaseModel):
    type: Literal["completed"]
    completed_at: datetime
    completed_by: str

class CancelledStatus(BaseModel):
    type: Literal["cancelled"]
    reason: str
    cancelled_at: datetime

from typing import Annotated, Union
from pydantic import Field

TaskStatus = Annotated[
    Union[PendingStatus, InProgressStatus, CompletedStatus, CancelledStatus],
    Field(discriminator="type"),
]

# Consumer gets type narrowing via match
def get_status_label(status: TaskStatus) -> str:
    match status.type:
        case "pending": return "Pending"
        case "in_progress": return f"In progress ({status.assignee})"
        case "completed": return f"Done on {status.completed_at}"
        case "cancelled": return f"Cancelled: {status.reason}"
```

### Input/Output Separation

```python
# Input: what the caller provides
class CreateTaskInput(BaseModel):
    title: str
    description: str | None = None

# Output: what the system returns (includes server-generated fields)
class Task(BaseModel):
    id: str
    title: str
    description: str | None
    created_at: datetime
    updated_at: datetime
    created_by: str
```

### Use NewType for IDs

```python
from typing import NewType

TaskId = NewType("TaskId", str)
UserId = NewType("UserId", str)

# Prevents accidentally passing a UserId where a TaskId is expected at analysis time
async def get_task(id: TaskId) -> Task: ...
```

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "We'll document the API later" | The types ARE the documentation. Define them first. |
| "We don't need pagination for now" | You will the moment someone has 100+ items. Add it from the start. |
| "PATCH is complicated, let's just use PUT" | PUT requires the full object every time. PATCH is what clients actually want. |
| "We'll version the API when we need to" | Breaking changes without versioning break consumers. Design for extension from the start. |
| "Nobody uses that undocumented behavior" | Hyrum's Law: if it's observable, somebody depends on it. Treat every public behavior as a commitment. |
| "We can just maintain two versions" | Multiple versions multiply maintenance cost and create diamond dependency problems. Prefer the One-Version Rule. |
| "Internal APIs don't need contracts" | Internal consumers are still consumers. Contracts prevent coupling and enable parallel work. |

## Red Flags

- Endpoints that return different shapes depending on conditions
- Inconsistent error formats across endpoints
- Validation scattered throughout internal code instead of at boundaries
- Breaking changes to existing fields (type changes, removals)
- List endpoints without pagination
- Verbs in REST URLs (`/api/createTask`, `/api/getUsers`)
- Third-party API responses used without validation or sanitization

## Verification

After designing an API:

- [ ] Every endpoint has typed input and output schemas
- [ ] Error responses follow a single consistent format
- [ ] Validation happens at system boundaries only
- [ ] List endpoints support pagination
- [ ] New fields are additive and optional (backward compatible)
- [ ] Naming follows consistent conventions across all endpoints
- [ ] API documentation or types are committed alongside the implementation
