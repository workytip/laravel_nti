# To-Do App (NTI Laravel Track)

Training project from the NTI Web Development track (2022): a small to-do app built while learning Laravel 8.

## What it does

- Sign up and log in with a hand-written auth controller (`AuthTaskController`)
- Create, list and delete tasks
- A custom middleware (`dateware`) that guards task deletion

## Stack

Laravel 8 · PHP · MySQL · Blade

## Run locally

```bash
cd To-Do-Project
composer install
cp .env.example .env
php artisan key:generate
# import ../todo-laravel.sql into a MySQL database, then set DB_* in .env
php artisan serve
```

> Early learning project, kept as a record of where I started. For my current work see [my profile](https://github.com/workytip).
