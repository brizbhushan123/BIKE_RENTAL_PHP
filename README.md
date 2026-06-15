# PedalPal Bike Rentals — Modernisation Report

> Legacy PHP 7 → PHP 8 / Bootstrap 5 upgrade assignment  
> Author: Brizbhushan Yadav · June 2026

---

## Table of Contents

1. [Quick Start](#1-quick-start)
2. [Project Structure](#2-project-structure)
3. [Overview of Changes & Rationale](#3-overview-of-changes--rationale)
4. [AI-Assisted Development](#4-ai-assisted-development)
5. [Key Assumptions, Trade-offs & Limitations](#5-key-assumptions-trade-offs--limitations)
6. [Integration into a Larger System](#6-integration-into-a-larger-system)

---

## 1. Quick Start

### Built-in PHP server (quickest)

```bash
composer install        # generate autoloader (one-time)
npm start               # php -S localhost:8080 -t public
# open http://localhost:8080
```

Run the file-watcher in a second terminal to auto-invalidate caches when you edit source data:

```bash
npm run watch
```

### VS Code "Full Stack" launch

Open the Run & Debug panel, select **Full Stack (PHP + Watcher)** and press ▶.  
Both the PHP server and the Node watcher start together in the integrated terminal.

### Docker

```bash
docker compose up       # app served on http://localhost:8080
```

The Dockerfile targets **PHP 8.4-apache** and runs `composer install` at build time.

---

## 2. Project Structure

```
BikeRentalWeb_php7/
│
├── public/                       ← Web root (DocumentRoot for Apache / -t for PHP server)
│   ├── index.php
│   ├── beach-cruisers.php
│   ├── mountain-bikes.php
│   ├── handlers/                 ← HTTP entry points (thin — delegate to Container)
│   │   ├── bike-handler.php
│   │   └── accessory-handler.php
│   ├── assets/
│   │   ├── css/bike-listing.css  ← shared styles for listing pages (CSS custom props)
│   │   └── js/bike-listing.js    ← shared JS logic for listing pages
│   └── .htaccess
│
├── templates/                    ← PHP partials (NOT web-accessible — outside public/)
│   ├── head.php                  ← <!DOCTYPE html> … </head>
│   ├── nav.php                   ← sticky navbar (parameterised via $navBackHref, $navLabel)
│   ├── toast.php                 ← Bootstrap Toast container div
│   ├── accessory-modal.php       ← shared accessory upsell modal
│   └── footer.php                ← Bootstrap JS + showToast() definition
│
├── src/                          ← PHP business logic (PSR-4, namespace PedalPal\)
│   ├── Repository/
│   │   ├── AbstractRepository.php   shared caching logic
│   │   ├── BeachCruiserRepository.php   XML-backed
│   │   ├── MountainBikeRepository.php   JSON-backed
│   │   └── AccessoryRepository.php      JSON-backed
│   ├── Service/
│   │   ├── BikeServiceInterface.php
│   │   ├── AbstractBikeService.php      shared rentBike / resetToDefaults
│   │   ├── BeachCruiserService.php
│   │   ├── MountainBikeService.php
│   │   └── AccessoryService.php         bundle discount, order validation
│   └── Container.php                    DI container (replaces static service locator)
│
├── SampleData/                   ← Flat-file "database" (outside web root — not HTTP-accessible)
│   ├── beach_cruisers.xml
│   ├── mountain_bikes.json       (normalised to snake_case)
│   └── accessories.json          (normalised to snake_case)
│
├── vendor/                       ← Composer-managed autoloader (outside web root)
├── docker/
│   ├── Dockerfile
│   └── apache.conf               ← sets DocumentRoot to public/
├── .vscode/                      ← settings.json, extensions.json, launch.json
├── watch.js                      ← ESM file-watcher (cache invalidation)
├── composer.json
├── package.json
├── docker-compose.yml
└── README.md
```

---

## 3. Overview of Changes & Rationale

### 3.1 PHP Architecture

#### From: manual `require_once` + static service locator

```php
// Every handler repeated this chain manually:
require_once __DIR__ . '/../data/BeachCruiserRepository.php';
require_once __DIR__ . '/../services/BeachCruiserService.php';
// ... 6 more lines
ApplicationServices::initialize($dataFolder);   // static global state
```

#### To: Composer PSR-4 autoloading + constructor DI

```php
require_once __DIR__ . '/../vendor/autoload.php';
$app = new Container(__DIR__ . '/../SampleData');
// All services wired automatically, lazily resolved on first access
```

**Rationale:** PSR-4 autoloading is the standard for all modern PHP. It eliminates the maintenance burden of the `require_once` chain, prevents double-inclusion bugs, and enables IDE intelligence (type inference, go-to-definition) to work correctly. The `Container` class makes dependencies explicit at the call site rather than hidden in global static state — a prerequisite for unit testing and future DI framework adoption.

---

#### Abstract base classes to eliminate copy-paste duplication

| Before                                                              | After                                                      |
| ------------------------------------------------------------------- | ---------------------------------------------------------- |
| `BeachCruiserRepository` (131 lines)                                | `AbstractRepository` (45 lines) + 3 × ~30-line subclasses  |
| `MountainBikeRepository` (113 lines)                                | subclass provides only `loadFromSource` + `writeToSource`  |
| `AccessoryRepository` (107 lines)                                   | subclass provides only `loadFromSource` + `writeToSource`  |
| `BeachCruiserService` (87 lines) + `MountainBikeService` (85 lines) | `AbstractBikeService` (35 lines) + 2 × ~25-line subclasses |

The three repositories had identical cache-freshness logic (`isCacheFresh`, `getAll`, `save`) copy-pasted verbatim. A single bug fix or improvement would have needed to be applied in three places. `AbstractRepository` centralises that logic; each subclass implements only the format-specific I/O.

---

### 3.2 Deprecated PHP Patterns Removed

Every function below either emits deprecation notices in PHP 7.2+ or is entirely removed in PHP 8.0. Running the original code on the server's PHP 8.4 runtime would have produced fatal errors.

| Deprecated pattern                              | Location                              | Replacement                                             | Why it matters                                                                                                                                                                                  |
| ----------------------------------------------- | ------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `create_function()`                             | `AccessoryService::getCompatibleWith` | Proper closure `fn(array $acc): bool =>`                | `create_function` is `eval()` in disguise — it compiles a string into bytecode at runtime, bypasses opcode caching, and is a code-injection vector if input escaping fails. Removed in PHP 8.0. |
| `each()`                                        | `BeachCruiserRepository::writeToXml`  | `foreach`                                               | `each()` advances a global internal array pointer; forgotten `reset()` calls silently skip entries. Removed in PHP 8.0.                                                                         |
| `FILTER_SANITIZE_STRING`                        | `AccessoryService::getCompatibleWith` | `strip_tags(trim(...))`                                 | The flag was inconsistent (stripped tags but encoded special chars without full HTML context), and was formally deprecated in PHP 8.1.                                                          |
| `@json_decode` error suppressor                 | Both handlers                         | `json_decode` + `json_last_error() !== JSON_ERROR_NONE` | The `@` operator hides all errors silently; `json_last_error()` gives the actual failure reason and allows a proper HTTP 400 response.                                                          |
| `unset($bike)` missing after `foreach (&$bike)` | `BeachCruiserService::rentBike`       | Added explicit `unset($bike)`                           | Without `unset`, `$bike` remains a reference to the last array element. Any subsequent write to `$bike` would silently corrupt the last entry in the array — a classic PHP footgun.             |

All new PHP files open with `declare(strict_types=1)` and carry full return-type declarations, making type errors throw instead of coerce silently.

---

### 3.3 Data Schema Normalisation

The original codebase used `snake_case` for beach cruisers (`bike_id`, `is_available`) and `PascalCase` for mountain bikes (`BikeID`, `IsAvailable`) and accessories (`AccessoryID`, `UnitPrice`). This inconsistency meant the JavaScript had to handle two different key formats in identically-structured pages.

All three data sources now use `snake_case` throughout:

```json
// Before — mountain_bikes.json
{ "BikeID": 101, "ModelName": "TrailBlazer X9", "IsAvailable": true }

// After
{ "bike_id": 101, "model_name": "TrailBlazer X9", "is_available": true }
```

The repositories normalise keys on load (the `loadFromSource` methods cast and rename), so the rest of the stack is insulated from the on-disk format. HTTP responses are also normalised: `Success` → `success`, `Message` → `message`, `TotalPrice` → `total_price`, etc.

---

### 3.4 Security Improvements

| Area                      | Change                                                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Input validation          | `$bikeType` sanitised with `strip_tags(trim())` before being used in array comparisons.                                  |
| Output encoding           | All string fields passed through `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` before JSON serialisation.                 |
| HTTP method enforcement   | `match()` expression returns `null` for unknown bike types, triggering explicit 400 response rather than silent failure. |
| File access               | `.htaccess` blocks direct HTTP access to `vendor/`, `src/`, `*.cache` files, `composer.json`, and `package.json`.        |
| `declare(strict_types=1)` | Prevents implicit integer-to-string coercions that could mask injection vectors.                                         |

---

### 3.5 Frontend — Bootstrap 5 + Vanilla JS

| Before                                        | After                                                                   |
| --------------------------------------------- | ----------------------------------------------------------------------- |
| jQuery 1.12.4 (EOL 2016)                      | Removed entirely — zero JS dependencies                                 |
| `$.ajax()` callbacks                          | `async`/`await` + `fetch()`                                             |
| `alert()` for errors                          | Bootstrap Toast stack (auto-dismiss, stackable, screen-reader friendly) |
| Plain text "Loading bikes…"                   | Bootstrap `spinner-border` component                                    |
| Custom modal (no focus trap, no keyboard nav) | Bootstrap Modal (Escape to close, focus locked, ARIA managed)           |
| Mixed inline styles                           | Bootstrap utility classes + minimal scoped CSS variables                |
| Inconsistent availability colouring           | `text-bg-success` / `text-bg-secondary` badges                          |

The mountain bikes page now shows all eight spec fields (brand, gear count, suspension, frame material, terrain, weight) in a structured spec list, rather than the minimal two-field display of the original.

---

### 3.6 Node.js / watch.js

| Before (Node 14-era)               | After (Node 22)                                           |
| ---------------------------------- | --------------------------------------------------------- |
| `var` declarations                 | `const`                                                   |
| `require()` CommonJS               | `import` ESM (`"type": "module"` in package.json)         |
| `new Buffer(str)` (DEP0005)        | `Buffer.from(str)`                                        |
| `url.parse()` (deprecated Node 11) | Removed — was unused after refactor                       |
| `fs.exists()` (deprecated Node 4)  | Removed — `fs.promises.unlink()` catches `ENOENT` instead |
| Nested callbacks                   | `async`/`await` with `fs.promises`                        |

---

## 4. AI-Assisted Development

### Tool used

**Claude Code** (Anthropic) — an agentic AI assistant embedded in VS Code. It has access to the full project file tree, can read and write files, run shell commands, and execute PHP/Node for validation.

---

### How AI was applied across the project

#### Phase 1 — Codebase analysis

The first task was asking the AI to read and summarise the entire project before writing a line. Rather than exploring manually, a single prompt surfaced every architectural issue, deprecated function, and inconsistency:

> _"Read the full BikeRentalWeb_php7 project — all PHP, HTML, JS, and data files — and give me a complete architectural map: layer structure, data flow, every intentionally deprecated pattern, inconsistencies, and security concerns."_

The AI's response identified the `create_function` code-injection risk, the missing `unset` after `foreach (&$ref)`, the mixed key casing, the copy-paste duplication across three repositories, and the static service locator pattern — all before any changes were made.

#### Phase 2 — Design decisions (interactive)

Rather than asking the AI to "just modernise it", the design was confirmed interactively:

> _"I want to refactor the repositories to remove duplication. Should I use a base class, a trait, or composition? What are the trade-offs for each in PHP 8 with only three concrete types?"_

The AI recommended a base class over a trait here because the repositories share _state_ (`$dataPath`, `$cachePath`) not just behaviour — traits cannot own instance properties in a meaningful way without mixing concerns. This was the reasoning used.

> _"The two bike services are structurally identical except for key names. If I normalise the JSON to snake_case, I can unify them in one abstract class. What changes downstream?"_

The AI traced the full impact: JSON files, both repositories, both handlers, both HTML pages, the JS `BUNDLE_IDS` reference, and the order submission payload format. This impact map was used as the implementation checklist.

#### Phase 3 — Code generation with constraints

Prompts specified not just _what_ to generate but _constraints_ the AI had to respect:

> _"Write `AbstractBikeService` in PHP 8, `declare(strict_types=1)`, constructor property promotion, unset the foreach reference, no docblocks unless the logic is non-obvious."_

> _"Rewrite `beach-cruisers.html` using Bootstrap 5.3 CDN and vanilla JS `fetch()`. Replace every `alert()` with a Bootstrap Toast. Replace the custom modal with `bootstrap.Modal`. The accessory order POST body must use `{accessory_id, quantity}` snake_case to match the new PHP handler."_

#### Phase 4 — Validation

After each major change, the AI ran live verification rather than relying on "it looks right":

```bash
# AI-generated smoke test — ran after every handler change
php -r "
  require 'vendor/autoload.php';
  \$c = new PedalPal\Container('SampleData');
  echo count(\$c->mountainBike()->getAll()) . ' bikes loaded\n';
"

# Full HTTP smoke test across all five endpoints
curl -s "http://localhost:8181/handlers/bike-handler.php?action=mountain" | ...
```

The mountain bikes handler initially failed because the JSON file still had PascalCase keys when the new repository expected snake_case — the test caught this before the UI was touched.

---

### Sample prompts used (verbatim or paraphrased)

| Prompt                                                                                                                                 | Outcome                                                                                                                                                             |
| -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _"Read the full project and give me an architectural map."_                                                                            | Identified all deprecated patterns, copy-paste duplication, and schema inconsistencies before any code was written.                                                 |
| _"What are the PHP 8 consequences of `create_function`, `each()`, `FILTER_SANITIZE_STRING`, and `@json_decode`?"_                      | Produced the exact replacement for each and explained why each one is a security or correctness risk, not just a style issue.                                       |
| _"Design a base class hierarchy that eliminates duplication across the three repositories. Show me the abstract interface first."_     | Produced `AbstractRepository` with the `loadFromSource`/`writeToSource` template-method pattern.                                                                    |
| _"Trace all downstream effects of normalising mountain bikes and accessories to snake_case."_                                          | Enumerated every file that needed changing, which became the implementation checklist.                                                                              |
| _"Write a docker-compose.yml and Dockerfile for PHP 8.4-apache with Composer, mod_rewrite, and a volume mount that excludes vendor/."_ | Produced working Docker config; the volume exclusion trick (`- /var/www/html/vendor`) ensures the bind-mount does not shadow the image's baked-in vendor directory. |
| _"Convert watch.js from CommonJS to ESM, remove all deprecated Node APIs, and explain each change."_                                   | Replaced `require`, `new Buffer`, `url.parse`, `fs.exists`, and nested callbacks in one pass.                                                                       |

---

### Where AI was _not_ used

- **Judgement calls on trade-offs** (e.g. whether to keep flat files or introduce a database) were made by the developer, informed by the AI's analysis but not delegated to it.
- **Business logic constants** (bundle IDs 1 & 3, discount rate 10%, default stock counts) were kept exactly as documented — the AI was instructed not to change values it could not verify against business requirements.
- **Security decisions** (what to block in `.htaccess`, what constitutes sufficient input sanitisation for a flat-file demo) were reviewed by the developer before accepting AI suggestions.

---

## 5. Key Assumptions, Trade-offs & Limitations

### Assumptions

| Assumption                                    | Basis                                                                            |
| --------------------------------------------- | -------------------------------------------------------------------------------- |
| PHP 8.x runtime available                     | System has PHP 8.4.21; the old "PHP 7" name is kept for assignment context only. |
| No external database required                 | The assignment specifies retaining the existing data schema.                     |
| SampleData files are writable at runtime      | Required for rent/reset operations. Docker config sets `www-data` ownership.     |
| Single-user / low-concurrency usage           | The flat-file persistence layer has no transaction support (see Limitations).    |
| Bootstrap and Bootstrap Icons served from CDN | Acceptable for a development/demo deployment; production would bundle assets.    |

### Trade-offs

**Flat-file storage retained vs. introducing PostgreSQL**

The assignment brief mentions PostgreSQL but specifies "existing database schema retained." The flat-file system was kept and cleaned up rather than migrated, because introducing a database would change the scope from _modernisation_ to _replatforming_ — a fundamentally different task. A migration path is described in Section 6.

**Bootstrap CDN vs. bundled assets**

Using CDN links keeps the project zero-build-step and runnable with `npm start` immediately. The trade-off is a network dependency and inability to customise Bootstrap's Sass variables. For production, the recommendation is `npm install bootstrap bootstrap-icons` and a Vite or Webpack bundle step.

**No PHP framework (Slim / Laravel) introduced**

A micro-framework like Slim would provide a router, middleware pipeline, and request/response objects. The trade-off is additional complexity for what are currently five endpoints. The current handler structure is compatible with Slim: each `case` block maps directly to a route callback. See Section 6 for the migration path.

**Abstract base class over interface for `AbstractBikeService`**

`AbstractBikeService` provides a concrete `rentBike` implementation that both subclasses inherit. An interface (`BikeServiceInterface`) is also defined for type-hinting at injection boundaries. If the two services ever needed different renting logic, the abstract implementation would be overridden — the interface contract remains unchanged.

### Limitations

**No transactional writes**

The `processOrder` method in `AccessoryService` deducts stock and then calls `$this->repo->save()`. If the process crashes between those two lines, stock is lost but the order is not recorded. In the current flat-file architecture this is unavoidable. A database with `BEGIN TRANSACTION / COMMIT` eliminates this.

**Race conditions on concurrent requests**

Two simultaneous requests renting the same bike can both read `is_available: true`, both proceed past the availability check, and both succeed. `file_put_contents` is not atomic on all platforms. At the current scale (demo, single user) this is acceptable. Mitigation at scale: advisory file locking (`flock`) or a database.

**Cache invalidation is eventually consistent**

The `.cache` sidecar files are written after the source file. A PHP process that reads between the JSON write and the cache write will get stale data for one request, then regenerate a fresh cache. In practice this is imperceptible; in a high-concurrency environment it requires a proper cache layer (Redis, APCu).

**No authentication or authorisation**

The reset endpoint (`?action=reset`) and the order endpoint are publicly accessible. For any real deployment these would require at minimum an API key or session check.

**Bootstrap Icons loaded from CDN**

Approximately 250 KB of icon font is loaded even though fewer than 20 icons are used. Subsetting the icon font or switching to inline SVG would reduce this.

---

## 6. Integration into a Larger System

The current architecture was deliberately structured to make each upgrade step incremental and non-breaking.

### 6.1 Adding a REST API layer

The handlers already produce JSON. Wrapping them in Slim 4 requires three changes:

1. Add `slim/slim` and `slim/psr7` to `composer.json`.
2. Create a front controller `public/index.php` that initialises a `Slim\App`, registers the `Container` as a DI provider, and maps routes to service calls.
3. Move the handler logic into action classes — each `case` block becomes a `__invoke` method.

The `Container` class is already PSR-11 compatible in shape (it has typed accessors); wrapping it in PHP-DI or passing it to Slim's built-in container requires minimal change.

### 6.2 Database backend (PostgreSQL)

The repository layer is the only place that touches the file system. Swapping flat files for PostgreSQL means:

1. Add `doctrine/dbal` (or raw PDO) to `composer.json`.
2. Implement `BeachCruiserRepository` by extending `AbstractRepository` and overriding `loadFromSource`/`writeToSource` with parameterised queries.
3. The service layer, handlers, and frontend require **no changes**.

The `AbstractRepository::save()` contract maps naturally to an upsert operation. Schema:

```sql
CREATE TABLE beach_cruisers (
    bike_id      SERIAL PRIMARY KEY,
    model_name   VARCHAR(100) NOT NULL,
    color        VARCHAR(60),
    frame_size   VARCHAR(20),
    daily_rate   NUMERIC(8,2) NOT NULL,
    is_available BOOLEAN NOT NULL DEFAULT TRUE
);
```

### 6.3 Authentication & authorisation

A Slim middleware placed before the route group can verify a JWT or session token:

```php
$app->group('/api', function (RouteCollectorProxy $group) {
    $group->get('/bikes/beach', BeachBikesAction::class);
    // ...
})->add(AuthMiddleware::class);
```

The `Container` would be extended with an `AuthService` that validates tokens against a `users` table. No changes to the existing `BeachCruiserService` or `AccessoryService` are required.

### 6.4 Docker and CI/CD

The provided `docker-compose.yml` is production-deployable with the addition of:

- An Nginx reverse proxy container (SSL termination, static asset serving).
- A PostgreSQL container (once the repository layer is migrated).
- An environment-variable block for `DB_HOST`, `DB_USER`, `DB_PASS`.

For CI (GitHub Actions / GitLab CI):

```yaml
- run: composer install --no-dev --optimize-autoloader
- run: php vendor/bin/phpunit # once unit tests are added
- run: docker compose build
- run: docker compose up -d
- run: curl -f http://localhost:8080/ # smoke test
```

### 6.5 Unit testing

The constructor-injection pattern in `AbstractBikeService` and `AccessoryService` makes them directly testable with PHPUnit:

```php
public function testRentBikeMarksItUnavailable(): void
{
    $repo    = $this->createMock(BeachCruiserRepository::class);
    $service = new BeachCruiserService($repo);

    $repo->method('getAll')->willReturn([
        ['bike_id' => 1, 'is_available' => true, ...]
    ]);
    $repo->expects($this->once())->method('save');

    $this->assertTrue($service->rentBike(1));
}
```

The original static `ApplicationServices` locator made mocking impossible — any test would instantiate real repositories and touch real files.

### 6.6 White-label / multi-tenant deployment

For a platform that serves multiple clients (e.g. different rental companies), the `Container` constructor accepts a `$dataFolder` path. Per-tenant data isolation is as simple as:

```php
$tenantId  = resolveTenantFromRequest($request);
$container = new Container("/var/data/tenants/{$tenantId}");
```

Combined with a database backend this becomes per-tenant schema separation — a natural extension of the existing design.

---

_End of report._
# BIKE_RENTAL_PHP
