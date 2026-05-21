# Benchmark #1 — Blog Publishing System with Dashboard

## Category: Laravel + Blade (web.php)
## Difficulty: Medium

## Description
Full blog website with an admin dashboard for writers, built entirely with Blade templates and web.php routes.

## Requirements

### Models & Migrations
- Post model with migration: `title`, `body`, `slug`, `published_at`, `status` (draft/published), `featured_image`
- Tag model with `posts_tags` pivot table
- User model with role field (admin/editor)

### CRUD & Validation
- Full CRUD for posts with FormRequest validation
- Prevent duplicate slugs
- Validate image uploads (type, size)
- Separate `StorePostRequest` / `UpdatePostRequest` classes

### Authorization
- Gates or Policies to distinguish Admin vs Editor roles
- Custom middleware blocking dashboard access for unauthenticated users

### Archive & Pagination
- Archive page with pagination (10 posts/page)
- Filter by tags

### File Upload
- Upload images to `storage/app/public`
- Use `Storage::url()` for display
- Run `php artisan storage:link`

### Blade Components
- `<x-post-card>` — post preview card
- `<x-tag-badge>` — tag label
- `<x-alert type="error">` — alert component with dynamic type

### Frontend
- Responsive Blade layout (Tailwind CDN acceptable)
- No additional CSS framework

## Technical Stack
- Laravel 11+ with Sanctum or Breeze
- Eloquent: `Post belongsToMany Tags`, `User hasMany Posts`
- `$fillable` properly configured

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | CRUD works, auth works, pagination works |
| Code Quality | 20% | FormRequests used, no mass assignment vulnerability |
| UI/Design | 15% | Responsive, modern Blade layout |
| Completeness | 15% | All components created, all features present |
| Architecture | 10% | Proper use of storage, gates, middleware |

## Key Differentiators
- Does the model understand `storage/app` vs `storage/app/public`?
- Does it use `$fillable` correctly and avoid mass assignment?
- Do Blade components have internal logic or are they just HTML?
