# Arknox Framework vs Laravel 12 — Benchmark Report

> **Environment:** Windows 10, 12 logical CPUs, PHP 8.2.12 with OPcache enabled for every server (JIT off), SQLite, Apache Bench (`ab`), 2,000 measured requests per row after 100 warm-up requests, concurrency 1.
>
> **Contenders:**
> - **Laravel 12.75.0** — the official `laravel/laravel` skeleton, served by `php -S` (what `php artisan serve` uses).
> - **Arknox on `php -S`** — the same server, so this row measures framework overhead only.
> - **Arknox `serve --turbo`** — the application boots once and stays in memory; each request runs through the same HTTP kernel, middleware, sessions and Eloquent.
>
> Both apps had identical routes, views, data (100 users), `APP_ENV=production`, `APP_DEBUG=false`, `php artisan optimize` / `php arknox optimize`, and the same SQLite settings (`journal_mode=wal`, `synchronous=normal`).

---

## 1. Default configuration (database sessions, full `web` middleware)

| Route | Laravel 12 (`php -S`) | Arknox (`php -S`) | Arknox `--turbo` | Turbo speedup | Turbo + keep-alive | Speedup |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `/bench/json` — JSON response | 177.9 req/s | 164.0 req/s | **784.8 req/s** | **4.41x (+341%)** | **1,001.1 req/s** | **5.63x (+463%)** |
| `/bench/db` — Eloquent count + 10 rows | 152.8 req/s | 142.8 req/s | **627.9 req/s** | **4.11x (+311%)** | **773.1 req/s** | **5.06x (+406%)** |
| `/bench/view` — Blade loop, 50 items + `@csrf` | 164.3 req/s | 156.2 req/s | **677.6 req/s** | **4.12x (+312%)** | **850.0 req/s** | **5.17x (+417%)** |

## 2. Stateless configuration (`SESSION_DRIVER=array`, API-style)

| Route | Laravel 12 (`php -S`) | Arknox (`php -S`) | Arknox `--turbo` | Turbo speedup | Turbo + keep-alive | Speedup |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `/bench/json` | 358.2 req/s | 379.9 req/s | **1,024.9 req/s** | **2.86x (+186%)** | **1,366.8 req/s** | **3.82x (+282%)** |
| `/bench/db` | 224.9 req/s | 208.8 req/s | **752.2 req/s** | **3.34x (+234%)** | **962.1 req/s** | **4.28x (+328%)** |
| `/bench/view` | 328.1 req/s | 343.3 req/s | **856.2 req/s** | **2.61x (+161%)** | **1,103.7 req/s** | **3.36x (+236%)** |

## 3. Memory and stability

| Metric | Laravel 12 (`php -S`) | Arknox (`php -S`) | Arknox `--turbo` |
| :--- | ---: | ---: | ---: |
| Server working set after the run | 52.4 MB | 51.0 MB | 72.4 MB |
| 21,000-request soak at concurrency 8 | — | — | 0 failed; memory flat at ~73 MB |

## 4. Native compiler (`php arknox build:native`)

CPU-bound functions compiled to a DLL and called from PHP through FFI, compared with the same functions in PHP:

| Workload | Rust backend vs PHP | Rust backend vs PHP + JIT | Pure-PHP x64 backend vs PHP | x64 backend vs PHP + JIT |
| :--- | ---: | ---: | ---: | ---: |
| `fib(32)` (recursion) | **34x** | **10.7x** | **16x** | **5.4x** |
| `countPrimes` (loops, modulo) | **12x** | 1.3x | **10x** | 1.1x |
| `collatz` (branches, arithmetic) | **23x** | 1.1x | **20x** | 1.0x |

A standalone compiled `.exe` peaks at **2.4–2.7 MB** of RAM (x64 backend, 4–5 KB file) or **3.2 MB** (Rust backend, ~120 KB file), while the same program in PHP peaks at **21–27 MB**.

---

## What the numbers mean

- **Arknox on `php -S` is the same speed as Laravel** (within ±8% run-to-run noise), because the request path is the same code. The gains come from the turbo server and the native compiler, not from a different router.
- **`serve --turbo` is 4–5.6x faster with Laravel's default session setup and 2.6–4.3x faster for stateless routes.** It removes the per-request framework boot, which is the largest cost in a PHP request.
- **Session storage is the main remaining cost.** With database or file sessions every request writes to disk; switching to Redis or `array` (for APIs) raises throughput further.
- **The native compiler helps CPU-bound code, not I/O.** It is for hot numeric functions (pricing, scoring, parsing, simulations); database- or network-bound requests do not get faster from it.
- The previous report's 10–38x figures compared a persistent server against a per-request server that rebuilt routes and connections on every call, and some test rows did different work on each side. They are replaced by this report.

## Reproduce

```bash
php arknox optimize
php arknox serve --turbo --port=9003          # Arknox turbo
cd public && php -S 127.0.0.1:9002 ../framework/Foundation/resources/server.php   # Arknox php -S
ab -n 2000 -c 1 http://127.0.0.1:9003/bench/json
ab -n 2000 -c 1 -k http://127.0.0.1:9003/bench/json
```
