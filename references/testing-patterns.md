# Testing Patterns Reference

Quick reference for common testing patterns across the stack. Use alongside the `test-driven-development` skill.

## Table of Contents

- [Test Structure (Arrange-Act-Assert)](#test-structure-arrange-act-assert)
- [Test Naming Conventions](#test-naming-conventions)
- [Common Assertions](#common-assertions)
- [Fixtures and Parametrize](#fixtures-and-parametrize)
- [Mocking Patterns](#mocking-patterns)
- [React/Component Testing](#reactcomponent-testing)
- [API / Integration Testing](#api--integration-testing)
- [E2E Testing (Playwright)](#e2e-testing-playwright)
- [Test Anti-Patterns](#test-anti-patterns)

## Test Structure (Arrange-Act-Assert)

```python
def test_creates_task_with_default_status():
    # Arrange: Set up test data and preconditions
    input_data = {"title": "Test Task", "priority": "high"}

    # Act: Perform the action being tested
    result = create_task(input_data)

    # Assert: Verify the outcome
    assert result.title == "Test Task"
    assert result.priority == "high"
    assert result.status == "pending"
```

## Test Naming Conventions

```python
# Pattern: test_[expected behavior]_[condition]
class TestTaskServiceCreateTask:
    def test_creates_task_with_default_pending_status(self): ...
    def test_raises_validation_error_when_title_is_empty(self): ...
    def test_trims_whitespace_from_title(self): ...
    def test_generates_unique_id_for_each_task(self): ...
```

## Common Assertions

```python
# Equality
assert result == expected            # Value equality
assert result is expected            # Identity (use for None/True/False)
assert result is None
assert result is not None

# Numbers
assert result > 5
assert result <= 10
import math
assert math.isclose(result, 0.3, rel_tol=1e-5)  # Floating point

# Strings
import re
assert re.search(r"pattern", result)
assert "substring" in result

# Collections
assert item in collection
assert len(collection) == 3
assert result == {"key": "value", **expected_fields}

# Exceptions
import pytest
with pytest.raises(ValidationError):
    fn()

with pytest.raises(ValidationError, match="specific message"):
    fn()

# Async
import pytest
@pytest.mark.asyncio
async def test_async_fn():
    result = await async_fn()
    assert result == expected_value

# Check pytest-asyncio raises
@pytest.mark.asyncio
async def test_async_raises():
    with pytest.raises(ValueError):
        await failing_async_fn()
```

## Fixtures and Parametrize

### Fixtures

```python
import pytest

@pytest.fixture
def sample_task():
    return {"id": "task-1", "title": "Buy groceries", "status": "pending"}

@pytest.fixture
def db_session():
    """Provide a transactional test database session."""
    engine = create_engine("sqlite:///:memory:")
    Base.metadata.create_all(engine)
    with Session(engine) as session:
        yield session
        session.rollback()

def test_complete_task(sample_task, db_session):
    task = db_session.add(Task(**sample_task))
    db_session.commit()
    result = complete_task(db_session, sample_task["id"])
    assert result.status == "completed"
```

### Parametrize

```python
import pytest

@pytest.mark.parametrize("title,expected_error", [
    ("", "Title is required"),
    ("a" * 201, "Title exceeds 200 characters"),
    ("  ", "Title cannot be blank"),
])
def test_create_task_validates_title(title, expected_error):
    with pytest.raises(ValidationError, match=expected_error):
        create_task({"title": title})
```

### conftest.py

```python
# tests/conftest.py — shared fixtures available to all tests
import pytest
from fastapi.testclient import TestClient
from app.main import app

@pytest.fixture(scope="session")
def client():
    return TestClient(app)

@pytest.fixture(autouse=True)
def reset_db():
    """Reset database state before each test."""
    yield
    clear_test_database()
```

## Mocking Patterns

### Mock Functions (pytest-mock)

```python
def test_sends_notification_on_task_completion(mocker):
    mock_notify = mocker.patch("app.tasks.send_notification")
    complete_task("task-1")
    mock_notify.assert_called_once_with(user_id="user-1", task_id="task-1")

def test_returns_cached_result(mocker):
    mock_fetch = mocker.patch("app.tasks.fetch_from_db", return_value={"id": "1"})
    result = get_task("1")
    assert result == {"id": "1"}
    mock_fetch.assert_called_once()
```

### Monkeypatch (built-in)

```python
def test_uses_env_feature_flag(monkeypatch):
    monkeypatch.setenv("FEATURE_NEW_DASHBOARD", "true")
    assert is_feature_enabled("new_dashboard") is True

def test_patches_time(monkeypatch):
    import app.tasks
    monkeypatch.setattr(app.tasks, "get_current_time", lambda: 1_700_000_000)
    result = create_task_with_timestamp({"title": "Test"})
    assert result.created_at == 1_700_000_000
```

### Mock at Boundaries Only

```
Mock these:                    Don't mock these:
├── Database calls             ├── Internal utility functions
├── HTTP requests              ├── Business logic
├── File system operations     ├── Data transformations
├── External API calls         ├── Validation functions
└── Time/Date (when needed)    └── Pure functions
```

## React/Component Testing

```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';

describe('TaskForm', () => {
  it('submits the form with entered data', async () => {
    const onSubmit = jest.fn();
    render(<TaskForm onSubmit={onSubmit} />);

    // Find elements by accessible role/label (not test IDs)
    await screen.findByRole('textbox', { name: /title/i });
    fireEvent.change(screen.getByRole('textbox', { name: /title/i }), {
      target: { value: 'New Task' },
    });
    fireEvent.click(screen.getByRole('button', { name: /create/i }));

    await waitFor(() => {
      expect(onSubmit).toHaveBeenCalledWith({ title: 'New Task' });
    });
  });

  it('shows validation error for empty title', async () => {
    render(<TaskForm onSubmit={jest.fn()} />);

    fireEvent.click(screen.getByRole('button', { name: /create/i }));

    expect(await screen.findByText(/title is required/i)).toBeInTheDocument();
  });
});
```

## API / Integration Testing

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_create_task_returns_201():
    response = client.post(
        "/api/tasks",
        json={"title": "Test Task"},
        headers={"Authorization": f"Bearer {TEST_TOKEN}"},
    )
    assert response.status_code == 201
    body = response.json()
    assert isinstance(body["id"], str)
    assert body["title"] == "Test Task"
    assert body["status"] == "pending"

def test_create_task_returns_422_for_invalid_input():
    response = client.post(
        "/api/tasks",
        json={"title": ""},
        headers={"Authorization": f"Bearer {TEST_TOKEN}"},
    )
    assert response.status_code == 422
    assert response.json()["detail"][0]["type"] == "string_too_short"

def test_create_task_returns_401_without_auth():
    response = client.post("/api/tasks", json={"title": "Test"})
    assert response.status_code == 401
```

## E2E Testing (Playwright)

```python
import pytest
from playwright.sync_api import Page, expect

def test_user_can_create_and_complete_task(page: Page):
    # Navigate and authenticate
    page.goto("/")
    page.fill('[name="email"]', "test@example.com")
    page.fill('[name="password"]', "testpass123")
    page.click('button:has-text("Log in")')

    # Create a task
    page.click('button:has-text("New Task")')
    page.fill('[name="title"]', "Buy groceries")
    page.click('button:has-text("Create")')

    # Verify task appears
    expect(page.locator("text=Buy groceries")).to_be_visible()

    # Complete the task
    page.click('[aria-label="Complete Buy groceries"]')
    expect(page.locator("text=Buy groceries")).to_have_css(
        "text-decoration-line", "line-through"
    )
```

## Test Anti-Patterns

| Anti-Pattern | Problem | Better Approach |
|---|---|---|
| Testing implementation details | Breaks on refactor | Test inputs/outputs |
| Snapshot everything | No one reviews snapshot diffs | Assert specific values |
| Shared mutable state | Tests pollute each other | Use fixtures with function scope |
| Testing third-party code | Wastes time, not your bug | Mock the boundary |
| Skipping tests to pass CI | Hides real bugs | Fix or delete the test |
| Using `pytest.mark.skip` permanently | Dead code | Remove or fix it |
| Overly broad assertions | Doesn't catch regressions | Be specific |
| No async error handling | Swallowed errors, false passes | Always `await` async tests |
