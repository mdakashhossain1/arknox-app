<p align="center">
  <img src="public/img/arknox-logo.svg" alt="Arknox Framework Logo" width="420">
</p>

<p align="center">
  <strong>Full-Stack PHP 8.2+ Web Framework with a Native Machine-Code Compiler, Turbo Persistent Server, Blade Views, React/Vite &amp; Built-in AI SEO</strong>
</p>

<p align="center">
  <a href="https://www.php.net/"><img src="https://img.shields.io/badge/PHP-8.2%20--%208.5%2B-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge" alt="License"></a>
  <img src="https://img.shields.io/badge/Version-12.75-FF2D20?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/Views-Blade-FF2D20?style=for-the-badge" alt="Blade Engine">
  <img src="https://img.shields.io/badge/Compiler-PHP%20%E2%86%92%20x86--64-F59E0B?style=for-the-badge" alt="Native Compiler">
  <img src="https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React + Vite">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-475569?style=for-the-badge" alt="Cross-Platform">
</p>

---

## 🌟 Framework Overview

**Arknox Framework** is a complete full-stack PHP framework — service container, routing, middleware, Eloquent ORM, migrations, Blade, queues, events, mail, notifications, broadcasting, scheduling, validation and authentication — extended with a **native compiler that turns strict PHP into x86-64 machine code**, a **persistent turbo server** (`php arknox serve --turbo`), **built-in Traditional & AI SEO** (`/robots.txt`, `/sitemap.xml`, `/llms.txt`), **security headers**, and **PHP upgrade tooling**.

### 🎯 Key Features & Capabilities

- **⚙️ Native Machine-Code Compiler (`php arknox build:native`)** — Compiles a strict, typed PHP subset to a Windows `.exe` or an FFI-callable `.dll`. Rust-style diagnostics (type errors, use-before-init, overflow, unreachable code), two backends: a **100% pure-PHP x86-64 emitter** with register allocation, or **Rust + LLVM `-O3`** when `rustc` is installed. Integer overflow and division by zero panic safely like Rust.
- **🚀 Turbo Persistent Server (`php arknox serve --turbo`)** — Boots the application once and keeps it in memory; every request still runs the full HTTP kernel, middleware, sessions and Eloquent, with per-request state reset. **4–5.6x the throughput of `php -S`** with default database sessions.
- **🎨 Blade Templates (`*.blade.php`)** — Layouts, components (`<x-...>`), slots, `@vite`, `@viteReactRefresh`, compiled view cache.
- **⚛️ React 19 + Node.js/Vite Ready** — `vite.config.js` + `resources/js/app.jsx` + `resources/css/app.css` wired via `@vite`.
- **🔍 Traditional & AI SEO** — `seo()` / `seo_meta()` / `Seo` facade for title, description, canonical, OpenGraph, Twitter Cards and JSON-LD, plus auto-registered `/robots.txt`, `/sitemap.xml` (built from your routes), `/llms.txt` and `/llms-full.txt`.
- **🏗️ Eloquent ORM & Multi-DB** — MySQL, MariaDB, PostgreSQL, SQLite and SQL Server with migrations, factories, seeders, relationships, eager loading and pagination. SQLite ships with WAL mode on.
- **📬 Queues, Events, Mail, Notifications, Broadcasting, Scheduler, Cache, Storage, HTTP Client, Process** — the complete full-stack toolkit, all built in.
- **🛡️ Security** — CSRF, rate limiting, session & token auth, policies/gates, Argon2id/Bcrypt hashing, AES-256 encryption, and automatic security headers (`X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, optional CSP, HSTS on HTTPS).
- **🔄 Forward-Compatible PHP 8.2 → 8.5+** — `php arknox upgrade:check` and `php arknox upgrade:fix` scan and safely auto-upgrade deprecated syntax with backups and lint checks.

---

## 🏆 Framework Rating & Performance Comparison

| Feature | **Arknox Framework** | Laravel 12 | Symfony | CodeIgniter | CakePHP |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Throughput without extra infrastructure** | ⭐⭐⭐⭐⭐ (**`--turbo`, 4–5.6x**) | ⭐⭐⭐ *(Octane needs Swoole/RoadRunner/FrankenPHP)* | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **Native Code Compilation** | ⭐⭐⭐⭐⭐ (**PHP → x86-64 `.exe`/`.dll`**) | ⭐ | ⭐ | ⭐ | ⭐ |
| **Full-Stack Feature Set** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Template Engine** | ⭐⭐⭐⭐⭐ (**Blade + `@vite`**) | ⭐⭐⭐⭐⭐ (**Blade**) | ⭐⭐⭐⭐⭐ (Twig) | ⭐⭐ | ⭐⭐⭐ |
| **Traditional & AI SEO** | ⭐⭐⭐⭐⭐ (**Built-in `llms.txt`**) | ⭐⭐ *(packages)* | ⭐⭐ | ⭐⭐ | ⭐⭐ |
| **Security Defaults** | ⭐⭐⭐⭐⭐ (**+ security headers**) | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **PHP 8.2–8.5+ Upgrade Tooling** | ⭐⭐⭐⭐⭐ (**`upgrade:check/fix`**) | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **Multi-Database Support** | ⭐⭐⭐⭐⭐ (**MySQL, PgSQL, SQLite, MSSQL**) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Cross-Platform Support** | ⭐⭐⭐⭐⭐ (**Win / macOS / Linux**) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |

### 📊 Measured Benchmark Summary

Laravel 12.75 skeleton vs Arknox, same machine, PHP 8.2.12 with OPcache, identical routes, data, caches and SQLite settings, `ab -n 2000 -c 1` (full method and raw numbers in [BENCHMARK_REPORT.md](BENCHMARK_REPORT.md)):

| Workload (database sessions) | Laravel 12 (`php -S`) | Arknox `--turbo` | Speedup | Turbo + keep-alive | Speedup |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **JSON response** | 177.9 req/s | **784.8 req/s** | **4.41x (`+341%`)** | **1,001.1 req/s** | **5.63x (`+463%`)** |
| **Eloquent query** | 152.8 req/s | **627.9 req/s** | **4.11x (`+311%`)** | **773.1 req/s** | **5.06x (`+406%`)** |
| **Blade view** | 164.3 req/s | **677.6 req/s** | **4.12x (`+312%`)** | **850.0 req/s** | **5.17x (`+417%`)** |

```text
JSON response   ( 1,001.1 vs 177.9 req/s) | [########################] 5.63x (+463%) | 0 failed
Blade view      (   850.0 vs 164.3 req/s) | [######################--] 5.17x (+417%) | 0 failed
Eloquent query  (   773.1 vs 152.8 req/s) | [#####################---] 5.06x (+406%) | 0 failed
```

| Native compiler (`build:native`) | vs plain PHP | vs PHP + JIT |
| :--- | :---: | :---: |
| **`fib(32)`** | **34x** | **10.7x** |
| **`collatz`** | **23x** | 1.1x |
| **`countPrimes`** | **12x** | 1.3x |
| **Compiled `.exe` peak RAM** | **2.7 MB** vs 21–27 MB | — |

> - On the plain `php -S` server Arknox and Laravel run at the same speed (same request path). The speedups come from `--turbo` and the native compiler.
> - Turbo soak test: 21,000 requests at concurrency 8, `0` failed, memory flat at ~73 MB.

---

## 🏗️ Framework Architecture

### Directory Structure

```text
arknox-framework/
├── app/
│   ├── Http/Controllers/        # Controller.php, HomeController
│   ├── Models/                  # Eloquent models (User.php)
│   └── Providers/               # AppServiceProvider
├── bootstrap/
│   ├── app.php                  # Application::configure() — routing, middleware, exceptions
│   ├── cache/                   # Cached config, routes, services & packages
│   └── providers.php            # Application service providers
├── config/                      # app, auth, cache, database, filesystems, logging, mail,
│                                # queue, services, session, security, seo
├── database/
│   ├── factories/               # Model factories
│   ├── migrations/              # Schema migrations (users, cache, jobs)
│   └── seeders/                 # Database seeders
├── framework/
│   ├── Native/                  # Native compiler: Analyzer, x86-64 assembler, PE writer, Rust backend
│   ├── Server/                  # Turbo persistent server (serve --turbo)
│   ├── Seo/                     # SEO manager, controller, facade & helpers
│   ├── Compatibility/           # upgrade:check / upgrade:fix engine
│   ├── Foundation/              # Application, HTTP & console kernels, bootstrappers
│   ├── Database/                # Eloquent ORM, query builder, schema, migrations
│   ├── View/                    # Blade compiler & view factory
│   └── ...                      # Auth, Cache, Queue, Events, Mail, Routing, Session, Validation, ...
├── public/
│   ├── img/                     # Brand emblems (arknox.png, arknox-logo.svg)
│   ├── build/                   # Compiled Vite + React assets (npm run build)
│   └── index.php                # Public web front controller
├── resources/
│   ├── css/app.css              # Frontend CSS entry
│   ├── js/app.jsx               # React 19 entry component
│   └── views/                   # Blade templates (*.blade.php)
├── routes/
│   ├── api.php                  # API routes (/api/health)
│   ├── console.php              # Closure commands & schedule
│   └── web.php                  # Web routes (/, /info, /react, /health)
├── storage/                     # Logs, sessions, cache & compiled views
├── .env.example                 # Environment configuration template
├── arknox                       # CLI entry point
├── composer.json                # PHP dependencies & PSR-4 autoloading
├── package.json                 # React 19 + Vite frontend dependencies
└── vite.config.js               # Vite + React plugin configuration
```

### Request Lifecycle

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Arknox Framework Request Flow                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  HTTP Request ──► serve --turbo (app stays booted)              │
│                   or public/index.php (boot per request)        │
│                          │                                      │
│                          ▼                                      │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │ HTTP Kernel ├───►│ Middleware  ├───►│   Router    │          │
│  │ • Providers │    │ • Session   │    │ • Groups    │          │
│  │ • Container │    │ • CSRF      │    │ • Bindings  │          │
│  │             │    │ • Throttle  │    │ • Names     │          │
│  └─────────────┘    └─────────────┘    └──────┬──────┘          │
│                                               │                 │
│                                               ▼                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │   Blade     │◄───│  Eloquent   │◄───┤ Controller  │          │
│  │  (.blade)   │    │ • Models    │    │ • DI        │          │
│  │ • Cached    │    │ • Builder   │    │ • Validate  │          │
│  └──────┬──────┘    └─────────────┘    └─────────────┘          │
│         │                                                       │
│         ▼                                                       │
│  HTTP Response (+ security headers, SEO meta)                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Installation & Quick Start

### 📋 System Requirements

- **PHP 8.2+** (forward-compatible through PHP 8.5+)
- **Extensions:** `ctype`, `curl`, `filter`, `hash`, `json`, `mbstring`, `openssl`, `pdo`, `session`, `tokenizer` (optional: `opcache`, `pdo_mysql`, `pdo_pgsql`, `pdo_sqlite`, `ffi`, `redis`)
- **Composer 2.x**
- **Node.js 20+** & **npm** *(for React + Vite frontend bundling)*
- **Optional:** Rust (`rustc`) for the LLVM backend of the native compiler

### ⚡ Project Setup

```bash
# 1. Install PHP & frontend dependencies
composer install
npm install
npm run build

# 2. Configure the environment
cp .env.example .env
php arknox key:generate

# 3. Create the database
php arknox migrate

# 4. Verify PHP 8.2–8.5+ compatibility
php arknox upgrade:check

# 5. Start the turbo server
php arknox serve --turbo
```

### 🌐 Cross-Platform Setup Notes

- **Windows:** PHP 8.2+ & Composer; run commands in PowerShell or Windows Terminal. The native compiler produces Windows x64 binaries.
- **macOS:** `brew install php composer node` then follow Quick Start; run `chmod +x arknox` if invoking `./arknox`.
- **Linux (Ubuntu/Debian):** `sudo apt install php8.2 php8.2-cli php8.2-mbstring php8.2-xml php8.2-curl php8.2-mysql php8.2-sqlite3 composer nodejs npm`.

---

## 🛠️ CLI Command Reference (`php arknox`)

### Arknox Commands

```bash
php arknox serve --turbo                       # Persistent in-memory server (or: php arknox serve:turbo)
php arknox serve:turbo --port=9000 --max-requests=50000
php arknox build:native module.php             # Compile to a native .exe (entry: function main(): int)
php arknox build:native module.php --dll       # Compile to a .dll callable from PHP via NativeLibrary
php arknox build:native module.php --backend=x64   # Pure-PHP machine-code emitter (no external tools)
php arknox build:native module.php --backend=rust  # Rust + LLVM -O3 backend
php arknox upgrade:check                       # Scan code for PHP 8.2–8.5+ deprecations
php arknox upgrade:fix                         # Auto-fix safe items with backups & lint check
```

### Application, Generators, Database & Queues

```bash
php arknox about                     # Environment, drivers & cache status
php arknox list                      # All available commands
php arknox serve                     # PHP development server
php arknox optimize                  # Cache config, routes, events & views
php arknox optimize:clear            # Clear all caches

php arknox make:controller UserController --resource
php arknox make:model Post -mfsc     # Model + migration + factory + seeder + controller
php arknox make:middleware EnsureTeam
php arknox make:request StorePostRequest
php arknox make:job ProcessPodcast
php arknox make:event OrderShipped / make:listener / make:mail / make:notification / make:policy

php arknox migrate                   # Run migrations
php arknox migrate:fresh --seed      # Rebuild the database and seed it
php arknox db:show                   # Database overview
php arknox route:list                # Registered routes
php arknox config:show app           # Inspect configuration
php arknox queue:work                # Process queued jobs
php arknox schedule:work             # Run the scheduler
php arknox down / up                 # Maintenance mode
```

---

## 🌟 Core Feature Guides

### ⚙️ Native Machine-Code Compiler

```php
<?php
// mathlib.php — strict subset: int/bool, functions, if/while/for, echo
declare(strict_types=1);

function fib(int $n): int
{
    return $n < 2 ? $n : fib($n - 1) + fib($n - 2);
}
```

```bash
php arknox build:native mathlib.php --dll
```

```php
use Arknox\Native\NativeLibrary;

$lib = NativeLibrary::load('mathlib.dll');   // requires the ffi extension
echo $lib->fib(32);                           // runs as machine code
```

Compile errors are reported like `rustc`:

```text
error[E0308]: mismatched types
 --> mathlib.php:7:12
  |
7 |     return true;
  |            ^^^^ expected `int`, found `bool`
```

### 🎨 Blade Templates

```blade
{{-- resources/views/layouts/main.blade.php --}}
<!DOCTYPE html>
<html lang="en">
<head>
    {!! seo_meta(isset($title) ? ['title' => $title] : null) !!}
    @viteReactRefresh
    @vite(['resources/css/app.css', 'resources/js/app.jsx'])
</head>
<body>
    @if ($msg = session('success'))
        <div class="alert alert-success">{{ $msg }}</div>
    @endif

    @yield('content')
</body>
</html>
```

```blade
@extends('layouts.main')

@section('content')
    <form method="POST" action="{{ route('contact.store') }}">
        @csrf
        <input type="text" name="name" value="{{ old('name') }}">
        @error('name') <p>{{ $message }}</p> @enderror
        <button type="submit">Send</button>
    </form>
@endsection
```

### 📊 Eloquent ORM & Query Builder

```php
use App\Models\User;
use Arknox\Support\Facades\DB;

$users = User::where('active', true)->with('posts')->latest()->paginate(15);

DB::transaction(function () {
    User::create(['name' => 'Developer', 'email' => 'dev@example.com', 'password' => 'secret']);
});
```

### 🔍 Traditional & AI SEO

- **`seo()` / `seo_meta()` / `Arknox\Seo\Facades\Seo`:** `<title>`, description, canonical, OpenGraph, Twitter Cards and JSON-LD.
- **Auto-registered endpoints** (configure in [config/seo.php](config/seo.php)):
  - `/robots.txt` — crawler rules + AI bot directives (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`).
  - `/sitemap.xml` — built from your configured pages and every public `GET` route.
  - `/llms.txt` & `/llms-full.txt` — Markdown manifests for AI agents & RAG systems.

### 🔒 Security

- **Built in:** CSRF tokens, `throttle` rate limiting, session & token guards, gates/policies, Argon2id/Bcrypt hashing, AES-256 encryption, Blade auto-escaping, prepared statements.
- **Security headers** on every `web` response, configured in [config/security.php](config/security.php): `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, optional `Content-Security-Policy` (`SECURITY_CSP`) and HSTS on HTTPS.

---

## 🧪 Verification & Health Endpoints

- **`GET /up`** — Framework health check.
- **`GET /health`** — Framework version, PHP version & memory usage.
- **`GET /api/health`** — Database and cache checks.
- **`GET /info`** — PHP extensions and runtime limits.
- **`GET /react`** — Vite-compiled React 19 page.

---

## 🚨 Troubleshooting

- **Missing `.env` / app key:** `cp .env.example .env && php arknox key:generate`.
- **Stale views or config:** `php arknox optimize:clear`.
- **Database check:** `php arknox db:show` and compare `.env` with [config/database.php](config/database.php).
- **PHP compatibility:** `php arknox upgrade:check` (then `php arknox upgrade:fix`).
- **Native DLL from PHP:** enable `extension=ffi` and `ffi.enable=1` in `php.ini`.

---

## 🚀 Production Deployment Checklist

- [ ] Set `APP_ENV=production`, `APP_DEBUG=false` and generate the key with `php arknox key:generate`
- [ ] `composer install --no-dev --optimize-autoloader` and `npm run build`
- [ ] `php arknox migrate --force`
- [ ] `php arknox upgrade:check` with zero issues
- [ ] `php arknox optimize`
- [ ] Serve `public/` behind Nginx/Apache, or run `php arknox serve --turbo` behind a reverse proxy with HTTPS (use `--max-requests` with a process supervisor to recycle workers)

---

## 📝 License

Arknox Framework is open-source software licensed under the [MIT License](LICENSE).
