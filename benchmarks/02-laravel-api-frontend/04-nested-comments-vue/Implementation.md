# Benchmark #4 — Nested Comments System — Laravel API + Vue 3

## Category: Laravel REST API + Frontend
## Difficulty: Hard

## Description
API for nested/threaded comments on articles, with a Vue 3 frontend rendering the comment tree.

## Backend Requirements (Laravel)

### Comment Model
- Self-referential: `parent_id` nullable foreign key
- `post_id`, `user_name`, `body`, `created_at`
- Soft Deletes enabled

### Recursive Resource
- `CommentResource` includes nested `replies`
- `GET /api/posts/{id}/comments` returns tree (max 2 levels deep)

### Depth Validation
- `POST /api/comments` validates tree depth (max 3 levels)
- Returns 422 if depth exceeded

### Soft Delete Behavior
- Deleted comments show placeholder: "This comment has been deleted"
- Replies remain visible under deleted parent

### N+1 Prevention
- Use `with('replies.replies')` eager loading

## Frontend Requirements (Vue 3)

### Recursive Component
- `<CommentNode>` renders itself for replies
- Composition API with `<script setup>`

### State Management
- Pinia store for comments

### Inline Reply
- Reply form appears below comment on "Reply" click
- Disappears after submission

### Infinite Scroll
- Root-level comments load via `IntersectionObserver`
- Spinner shown while loading more

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | Nesting works, soft delete placeholder shows |
| Code Quality | 20% | N+1 solved, recursive resource correct |
| UI/Design | 15% | Thread indentation clear, reply form UX |
| Completeness | 15% | Infinite scroll, depth validation, soft delete |
| Architecture | 10% | Pinia store clean, recursive component correct |

## Key Differentiators
- Does the model understand recursive components in Vue?
- Does it handle N+1 query problem with `with('replies.replies')`?
- Does Soft Delete work correctly with the Resource?
