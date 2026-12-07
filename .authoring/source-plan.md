# Source plan — The response nobody can read

*Ordered, verifiable steps for the case-project source work, executed outside Fito in the
creator's own harness. Each step states its intent, the file-level actions, and a verification.
A step without a passing check is not done.*

**Scenario:** greenfield · **Solution branch:** `case/solution-v1.0.0` · **Starter branch:** `main`

Every command runs from the case project's root. `./gradlew` means the project's own wrapper —
execute it as `./gradlew …` (Linux/macOS) or `gradlew.bat …` (Windows).

---

## S1 — Scaffold the project and its build

**Intent:** a complete, buildable Kotlin 2 / Gradle 9 project whose tooling accepts JDK 21 *or
newer*, before a line of the service exists.

**Actions**

1. `gradle init`-style layout by hand (or `gradle init --type kotlin-application`), then keep only
   the files listed below.
2. `settings.gradle.kts` — `rootProject.name = "probe"`.
3. `build.gradle.kts`:
   - `plugins { kotlin("jvm") version "<newest 2.x release>" }` — resolve the version, do not
     invent one (S1 check 2). 
   - `java { sourceCompatibility = JavaVersion.VERSION_21; targetCompatibility = JavaVersion.VERSION_21 }`
     and Kotlin `compilerOptions { jvmTarget = JvmTarget.JVM_21 }` — a **floor**: do not declare
     `jvmToolchain(<exact>)`, which would pin one JDK and reject newer installs.
   - `dependencies { testImplementation(kotlin("test")) }` and
     `testRuntimeOnly("org.junit.platform:junit-platform-launcher")` — the launcher is what makes
     Gradle 9 actually run the suite.
   - `test { useJUnitPlatform() }`.
4. `gradle wrapper --gradle-version <newest 9.x>` — commits `gradlew`, `gradlew.bat`,
   `gradle/wrapper/gradle-wrapper.jar`, `gradle/wrapper/gradle-wrapper.properties` (the wrapper
   is the only place a full tool version appears; it is a fetched tool, not a dependency pin).
5. `.gitignore` — `.gradle/`, `build/`, `out/`, `.idea/`, `*.iml`.
6. `README.md` — the service's own README: what `GET /orders` answers, the layout, and that it is
   run with `./gradlew test`. No mention of media types, headers, or anything about the case.

**Verification**

1. `./gradlew --version` → prints Gradle **9.x** and a JVM of **21 or newer**.
2. `./gradlew build` → `BUILD SUCCESSFUL`. If the Kotlin plugin version was wrong, the failure
   lists the versions available; take the newest 2.x from it and re-run.
3. `./gradlew dependencies --configuration testRuntimeClasspath` → every resolved Kotlin and JUnit
   artifact is inside the declared major lines (Kotlin 2.x; no hand-written patch version in
   `build.gradle.kts` for the plugin beyond the resolved 2.x release).

---

## S2 — Implement the project's HTTP DSL

**Intent:** `HttpServer`, the type every code fragment in the case's knowledge components uses —
owned by the project, backed by the JDK, with the external shape fixed by `source-spec.md`.

**Actions** — `src/main/kotlin/HttpServer.kt`, package `probe`:

- `class HttpServer(private val port: Int)` wrapping a `com.sun.net.httpserver.HttpServer`
  (JDK built-in; no dependency).
- `fun get(path: String, handler: (Exchange) -> Unit): HttpServer` — registers a context for the
  path, creates an `Exchange` per request, runs the handler, then writes the staged header(s) and
  body. Returns `this` so registrations chain.
- `fun start()` — binds and starts listening on `port`.
- `class Exchange` with `fun header(name: String, value: String)` and `fun body(text: String)`,
  each staging into per-exchange state (the handler body must be free to call them in any order;
  they are written to the wire after the handler returns).
- A client-side `fun request(path: String): Response` for tests — issues a real `GET` on
  `http://localhost:<port><path>`, and returns `Response(body: String, mediaType: String)` where
  `mediaType` is the declared `Content-Type` with any `;`-parameters removed (so
  `text/plain; charset=utf-8` reads as `text/plain`).

**Verification**

1. `./gradlew compileKotlin` → `BUILD SUCCESSFUL`.
2. `git grep -n 'header(' src/main/kotlin/HttpServer.kt` → the staging call exists (the handler's
   `exchange.header(...)` is not a silent no-op).

---

## S3 — Write the working service (solution semantics, on the scaffold)

**Intent:** the correct service first, so the green state is real before the defect exists.

**Actions**

1. `src/main/kotlin/App.kt` — package `probe`, with `fun main()`:
   - `val server = HttpServer(7000)`
   - `server.get("/orders") { exchange -> exchange.header("Content-Type", "application/json"); exchange.body("""[{"id":1,"total":42.00}]""") }`
   - `server.start()`
2. `logs/app.log` — two lines recording production traffic against the correct service:
   `GET /orders -> 200 (application/json)` (twice).

**Verification**

1. `./gradlew compileKotlin` → `BUILD SUCCESSFUL`.
2. `git grep -n 'application/json' src/main/kotlin/App.kt` → exactly the header line, no more.

---

## S4 — Seed the case's test

**Intent:** the contract's failing-test name exists, verbatim, and passes on the correct service.

**Actions** — `src/test/kotlin/ContentTypeTest.kt`, package `probe`:

```kotlin
class ContentTypeTest {
    private val app = HttpServer(7000).get("/orders") { exchange ->
        exchange.header("Content-Type", "application/json")
        exchange.body("""[{"id":1,"total":42.00}]""")
    }

    @Test
    fun `answers with a JSON media type`() {
        val response = app.request("/orders")
        assertEquals("application/json", response.mediaType)
    }
}
```

The class name `ContentTypeTest` and the backticked method name `answers with a JSON media type`
are **contract values** — they must match `starter_state/known_state.yaml` exactly on both
branches.

**Verification**

1. `./gradlew test` → `BUILD SUCCESSFUL`, `1 test completed`.
2. `./gradlew test --tests 'ContentTypeTest' --info | grep -i "answers with a JSON media type"` →
   the test is named in the run (guards against a silently skipped or misnamed test).

---

## S5 — Commit the green state and cut the solution branch

**Intent:** the solution state exists as a real branch off a passing tree.

**Actions**

1. `git add -A && git commit -m "Add the order service with its content-type test"`
2. `git checkout -b case/solution-v1.0.0`
3. Nothing else changes on this branch — the tree is already the solution.

**Verification**

1. `git branch --list 'case/solution-v*'` → `* case/solution-v1.0.0`.
2. `./gradlew test` on this branch → `BUILD SUCCESSFUL`, `1 test completed`.

---

## S6 — Realize the starter contract on `main`

**Intent:** the defect the ticket describes, and nothing else.

**Actions**

1. `git checkout main`
2. `src/main/kotlin/App.kt` — change exactly one string: the handler's `Content-Type` value from
   `application/json` to `text/plain`. Change nothing else: not the path, not the body, not the
   route count, no comment.
3. `logs/app.log` — both lines become `GET /orders -> 200 (text/plain)`.
4. `git add -A && git commit -m "Log the request media type"` (a plausible commit message; it must
   not describe the defect as a defect).

**Verification**

1. `./gradlew test` → **`BUILD FAILED`**, with exactly:
   `ContentTypeTest > answers with a JSON media type FAILED` and an assertion message of the form
   `expected: <application/json> but was: <text/plain>`.
2. `git grep -n 'application/json' src/main` → **no output** (the solution is not on the starter
   branch; the test file may still name it — it is under `src/test/`).

---

## S7 — Verify both terminal states end to end

**Intent:** the two states are proven, not assumed, and the learner's tool line is a floor.

**Actions** — no file changes; verification only.

**Verification**

1. On `main`: `./gradlew test` fails with **exactly one** failing test, named
   `answers with a JSON media type`; `./gradlew compileKotlin` succeeds; `git status` is clean.
2. On `main`: `./gradlew test --continue` output mentions no other failure — no collateral red.
3. On `case/solution-v1.0.0`: `./gradlew test` → `BUILD SUCCESSFUL`, `1 test completed`;
   `git status` clean.
4. **Learner floor:** repeat check 3 with a JDK newer than 21 installed (e.g. 25) → still
   `BUILD SUCCESSFUL`. If the build refuses the newer JDK, remove any exact-toolchain pin from
   `build.gradle.kts` and re-run — a pinned JDK is the one failure this gate is designed to catch.
5. `git log --oneline --all` → `main` carries the defect commit, `case/solution-v1.0.0` does not.

---

## S8 — Hand back to Fito

**Intent:** the finished tree gets its fresh attestation before publishing.

**Actions** — back in the Fito TUI, on the case working directory:

1. Refine `.case/artifacts.yaml` against the now-real tree — annotate at least:
   `src/main/kotlin/App.kt` (`target`), `src/test/kotlin/ContentTypeTest.kt` (`evidence`),
   `logs/app.log` (`reference`). It is `artifacts: []` today and is finalized here.
2. Refine `.case/solution/notes.md` against the built tree — confirm the seeded test's fully
   qualified name and the branch name.
3. Re-run **Generate the case** (`/fito-case-generate --dir case/`) — its re-validate mode — for
   the fresh attestation and reference set.
4. **Publish** (`/fito-publish-case`).

**Verification**

1. `node "<fito-case-author skill dir>/validate.js" "case"` → `"ok": true` with an attestation and
   the reference set.
2. `git status` shows only `.case/` changes before the final commit — no build outputs, no source
   edits at this stage.

---

## Contract trace

Every entry the contract names has a counterpart above; nothing is left implicit.

| Contract entry | Realized in |
|---|---|
| `known_state.failing_tests`: `ContentTypeTest.answers with a JSON media type` | S4 (creates it, named verbatim) → S6 (makes it fail) → S7.1 (verified as the only failure) |
| `known_state.build_status: failing` | S6.1 / S7.1 — the suite is red because of that one test |
| `starter_state/description.md`: `src/main/kotlin/App.kt`, `ContentTypeTest.kt`, `logs/app.log` | S2–S3 (files), S4 (test), S6.3 (log content for the starter branch) |
| Deliverable `code_change` (`src/main/kotlin/App.kt`) | S6.2 — the single-string defect is the change the learner reverses |
| Deliverable `tests_passing` | S5.2 (solution) / S7.3 |
| Deliverable `written_explanation` | no source counterpart — authored by the learner in their submission |
| Constraint: test unmodified on both branches | S4 writes it once; S6 touches only `App.kt` and the log |
| Constraint: `GET /orders` on port 7000 | S3.1 / S6.2 — path, method and port are never edited |
| Constraint: one route, no new dependency | S2 (JDK-backed DSL), S3.1 (single registration) |
| `solution.yaml` branch `case/solution-v1.0.0` | S5.2, verified S5.1 |
| Situation fiction (`README.md`, ticket's "capture of one call") | S1.6 (README), S3.2 / S6.3 (`logs/app.log`) |

## Gaps and advisories

1. **`HttpServer`'s implementation is not specified by any fetched knowledge.** No component and no
   ingested file shows where the type comes from — the fragments use it with no import and no
   manifest entry, and `task/constraints.md` forbids a new runtime dependency. The spec therefore
   fixes its *external shape* from the fragments and leaves the internals to S2, verified by
   compilation and by the seeded test's observed failure mode. Not a contract conflict.
2. **The contract declares no `automated` rubric criterion**, so `./gradlew test` is the plan's
   verification and the case's evidence, but not a rubric gate. If a scored command is wanted,
   that is a `.case/` change (`/fito-case-generate`), not a source change.
3. **`logs/app.log` states the wrong media type on the starter branch.** That is the situation
   fiction's evidence — the ticket's "capture of one call" — not a spoiler: it shows the symptom,
   not where or how to repair it.
