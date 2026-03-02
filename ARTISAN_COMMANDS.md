# Laravel Artisan Commands (Cheat Sheet)

This is a practical list of commonly used `php artisan` commands. Use it as a quick reference.

---

## Project Setup
- `php artisan key:generate` — generate app key
- `php artisan serve` — start local dev server

---

## App Scaffolding (make:)
- `php artisan make:controller PostController`
- `php artisan make:controller PostController --resource`
- `php artisan make:model Post`
- `php artisan make:model Post -m` — model + migration
- `php artisan make:model Post -mfs` — model + migration + factory + seeder
- `php artisan make:migration create_posts_table`
- `php artisan make:seeder PostSeeder`
- `php artisan make:factory PostFactory --model=Post`
- `php artisan make:middleware CheckRole`
- `php artisan make:request StorePostRequest` — form request validation
- `php artisan make:policy PostPolicy --model=Post`
- `php artisan make:resource PostResource` — API resource
- `php artisan make:event PostCreated`
- `php artisan make:listener SendPostNotification`
- `php artisan make:job ProcessPost`
- `php artisan make:mail PostPublished`
- `php artisan make:notification PostNotification`
- `php artisan make:command SyncPosts` — custom Artisan command

---

## Database & Migrations
- `php artisan migrate` — run migrations
- `php artisan migrate:status` — show migration status
- `php artisan migrate:rollback` — rollback last batch
- `php artisan migrate:refresh` — rollback + rerun all
- `php artisan migrate:fresh` — drop all tables and rerun migrations
- `php artisan db:seed` — run DatabaseSeeder
- `php artisan db:seed --class=PostSeeder`

---

## Database & Models
- `php artisan tinker` — REPL for testing models
- `php artisan model:show Post` — model details (Laravel 8+)

---

## Routes & Cache
- `php artisan route:list` — list routes
- `php artisan route:cache` — cache routes
- `php artisan route:clear` — clear route cache

---

## Config & Cache
- `php artisan config:cache` — cache config
- `php artisan config:clear` — clear config cache
- `php artisan cache:clear` — clear application cache
- `php artisan view:cache` — cache compiled views
- `php artisan view:clear` — clear compiled views
- `php artisan optimize` — cache config, routes, views
- `php artisan optimize:clear` — clear all optimization caches

---

## Queues & Jobs
- `php artisan queue:work` — process jobs
- `php artisan queue:listen` — listen for jobs
- `php artisan queue:restart` — restart queue workers
- `php artisan queue:failed` — list failed jobs
- `php artisan queue:retry {id}` — retry failed job

---

## Storage & Files
- `php artisan storage:link` — create storage symlink

---

## Scheduler
- `php artisan schedule:run` — run scheduled tasks
- `php artisan schedule:work` — keep scheduler running

---

## Maintenance
- `php artisan down` — put app in maintenance
- `php artisan up` — bring app back online

---

## Testing
- `php artisan test` — run tests

---

## Help
- `php artisan list` — list all commands
- `php artisan help migrate` — help for a command

---

If you want a shorter version or commands specific to your project, tell me and I’ll trim it down.
