# Source spec — The response nobody can read

*What the case project's source must be. Written from the `.case/` contract in this tree; the
work itself happens outside Fito. Every value the work depends on is stated inline.*

**Scenario:** greenfield. The starter source is built from scratch; the `.case/` contract is the
only thing that exists today.

---

## Project

A single-module Kotlin/Gradle project: a small order service with one HTTP endpoint, its test
suite, a README and a request log. It is the tree the case's fiction describes — the inherited
service from the ticket in `situation/02_report.md`.

**Stack (major lines; the plan resolves actual releases):**

| Tool | Line | Provided by | Meaning |
|---|---|---|---|
| JDK | 21 | **learner** | the learner installs JDK 21 **or newer**; the build treats 21 as a floor, with no upper limit |
| Gradle | 9 | project | fetched by the project's own wrapper (`gradlew`) |
| Kotlin | 2 | project | fetched by the build (Kotlin JVM plugin, test library) |
| JUnit platform launcher | (whatever Gradle 9 needs) | project | declared so Gradle 9 actually runs the tests |
| Probe e816cd6f | 1 | project | the case project owns its `HttpServer` type; no external dependency is fetched |

**Layout**

```
settings.gradle.kts
build.gradle.kts
gradlew, gradlew.bat, gradle/wrapper/…
.gitignore
README.md
src/main/kotlin/HttpServer.kt        # the service's tiny HTTP DSL (see below)
src/main/kotlin/App.kt               # the service: HttpServer(7000) + GET /orders
src/test/kotlin/ContentTypeTest.kt   # the case's seeded test
logs/app.log                         # a few production requests
```

**The HTTP DSL is part of the project, not a dependency.** Nothing in the ingested knowledge or in
the technology's vocabulary shows `HttpServer` coming from a library: the code fragments use it
with no import and no manifest entry, and `task/constraints.md` forbids adding a runtime
dependency. So the project owns the type, implemented over the JDK's built-in
`com.sun.net.httpserver` server (available on JDK 21 and every newer line).

Its **external shape is fixed** by the case's knowledge components and must match exactly:

- `HttpServer(port: Int)` — constructs a server bound to that port, not yet listening.
- `.get(path: String, handler: (exchange) -> Unit)` — registers a route for that path and method;
  returns the server, so calls can be chained.
- `.start()` — begins listening.
- `exchange.header(name: String, value: String)` — stages one response header field.
- `exchange.body(text: String)` — stages the response body.
- `.request(path: String)` — the client side used by tests; returns a response object whose
  `.mediaType` is the **type/subtype portion** of the declared `Content-Type` (parameters such as
  `charset` excluded), and which carries the response body.

Implementing the wrapper's internals is the creator's work; nothing below prescribes private
members beyond that shape.

**Fiction the tree must tell.** `README.md` reads as the service's own README — what it does
(`GET /orders` answers with the orders as JSON), its layout, and that it is run with
`./gradlew test`. `logs/app.log` holds a few request lines in the form
`GET /orders -> 200 (<media type>)`, matching what the running service declares on that branch.

---

## Starter state — branch `main` (the branch that carries `.case/`)

The learner receives the service **as the ticket describes it**: answering, correct data, unusable
answer.

- **Failing test, by name:** `ContentTypeTest.answers with a JSON media type` — in
  `src/test/kotlin/ContentTypeTest.kt`, class `ContentTypeTest`, method declared with backticks
  exactly as written. It builds the route, asks `request("/orders")` and asserts
  `assertEquals("application/json", response.mediaType)`.
- **How it must fail:** on that assertion — `expected: application/json but was: text/plain`. Not
  a compile error, not an exception, not a timeout.
- **Build status:** `failing` — the suite is red because of that one test, and only that one.
- **What the defect is:** the `/orders` handler stages `Content-Type: text/plain` while its body is
  the JSON orders array. `logs/app.log` on this branch records the same wrong declaration, e.g.
  `GET /orders -> 200 (text/plain)`.
- **What must NOT be present:** any occurrence of `application/json` in `src/main/`; any comment,
  TODO, or README sentence pointing at the header, the media type, or the fix; any second route or
  alternate handler; any change to the seeded test. `git grep -n 'application/json' src/main` on
  this branch returns nothing.
- Everything else builds and runs: `./gradlew compileKotlin` succeeds, and the service starts and
  answers on port 7000.

---

## Solution state — branch `case/solution-v1.0.0`

The same tree with the defect absent: the `/orders` handler declares `Content-Type:
application/json` beside the JSON body it already sends, and `logs/app.log` records
`(application/json)`.

**Gates.** The `.case/rubric.yaml` contract carries **no `automated` or `hybrid` criteria** — both
criteria are `ai` — so there is no rubric gate command to satisfy verbatim. The observable check
the source work uses, and the one the case's own test states, is:

```
./gradlew test        → BUILD SUCCESSFUL; 1 test, 0 failed
```

**Deliverables the solution demonstrates** (from `task/deliverables.yaml`):

| Deliverable | In the source |
|---|---|
| `code_change` in `src/main/kotlin/App.kt` | the handler's declared media type differs between branches — that single line is the repair |
| `tests_passing` | `./gradlew test` green on the solution branch |
| `written_explanation` | not a source artifact — the learner writes it in their submission |

---

## Constraints on the source

From `task/constraints.md`, binding both branches:

- The seeded test may not be modified, renamed or deleted — its name and assertion are identical on
  `main` and on `case/solution-v1.0.0`.
- The endpoint stays `GET /orders` on port 7000, on both branches.
- Exactly one route answers `/orders`; no duplicate or fallback handler.
- No new runtime dependency: the JDK's own HTTP server backs the DSL, and the only declared
  dependencies are the Kotlin test library and the JUnit platform launcher — both project-provided.

## Build rules that make the gates runnable

- **Complete build config:** the build files declare the Kotlin JVM plugin, `kotlin("test")` and
  `junit-platform-launcher` (`testRuntimeOnly`) so Gradle 9 executes the suite; `./gradlew test`
  is a command the build actually declares.
- **No patch pins:** dependency and plugin versions are the declared major lines (Kotlin 2,
  whatever JUnit platform Gradle 9 needs). The scaffold step resolves a real release for each and
  records it; no fabricated patch version is written into the files.
- **The learner's JDK is a floor, not a pin:** the build targets 21 (`jvmTarget = "21"`) and does
  **not** pin an exact toolchain JDK, so a learner with JDK 25 installed builds exactly as one with
  21 does.
- **A `.gitignore`** covering `.gradle/`, `build/`, `out/`, `.idea/` — so every gate runs against
  source, and the starter branch starts clean.
