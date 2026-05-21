# Benchmark #3 — Task Manager — Laravel API + React

## Category: Laravel REST API + Frontend
## Difficulty: Hard

## Description
Full REST API with Laravel for task management, consumed by a separate React frontend.

## Backend Requirements (Laravel)

### API Resources
- `TaskResource` and `TaskCollection` with proper formatting
- Consistent JSON:API or Laravel resource structure

### Authentication
- Laravel Sanctum (SPA token-based)
- Login / Register / Logout endpoints

### Endpoints
- `GET /api/tasks` — list with filtering
- `POST /api/tasks` — create
- `PUT /api/tasks/{id}` — update
- `DELETE /api/tasks/{id}` — delete
- `PATCH /api/tasks/{id}/toggle` — toggle completion

### Filtering
- Query parameters: `?status=done&priority=high&due=today`
- Proper query scopes in Eloquent

### Rate Limiting
- 60 req/min for authenticated users
- 10 req/min for guests

### Testing
- 5 test cases on main endpoints using `RefreshDatabase`

## Frontend Requirements (React)

### Setup
- Vite + React (NOT Create React App)
- TypeScript encouraged (scored positively)

### State Management
- `useState` + `useReducer` (no Redux)
- Custom hook: `useTasks()` with fetch/create/update/delete

### Optimistic UI
- Task appears immediately in UI before API response
- Reverts state on API failure

### Error Handling
- Toast notifications on request failure
- Differentiate network error vs validation error

### Dark Mode
- CSS Variables + toggle button
- Preference saved in localStorage

### CORS
- Configured for `localhost:5173`
- axios instance with `baseURL` and `withCredentials: true`

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | API returns correct status codes (201, 204, 422) |
| Code Quality | 20% | TypeScript used, hooks clean, API resources proper |
| UI/Design | 15% | Loading/error/empty states handled |
| Completeness | 15% | All endpoints, filtering, rate limiting, tests |
| Optimistic UI | 10% | Handles API failure gracefully, reverts state |

## Key Differentiators
- Does the API follow REST conventions (correct status codes)?
- Does React handle loading/error/empty states?
- Does Optimistic UI revert on failure?
