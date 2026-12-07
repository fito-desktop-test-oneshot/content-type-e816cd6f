# Evaluator notes — the response nobody can read

*Evaluator-only. Never served to the learner; refined after the source work exists.*

## The intended approach

The service's route stages two things on the exchange: a `Content-Type` header declaring
`text/plain`, and the body — a JSON array of orders. The payload is correct. What the response
says about itself is not: a consumer that trusts the declared media type treats the answer as
unstructured text and never parses it, which is exactly the ticket's symptom (a `200`, the right
data, nothing renderable).

The repair is on the response's metadata: declare the payload as JSON (`application/json`) in
the handler, leaving the body untouched. Nothing else in the service needs to change — the
route, the path, the port and the data all stay as they are.

The tempting wrong turns, each visible in a learner's diff:

- rewriting the body (pretty-printing, re-serializing) while leaving the declaration alone — the
  payload was never the problem, and the seeded test still fails;
- removing or weakening `ContentTypeTest` — the constraint forbids it, and the case's whole
  evidence base goes with it;
- adding a second route or a client-side workaround — the ticket explicitly refuses a client
  change.

## What each criterion should see

### `repair-response-contract` (60, `ai`)

Read the diff, not the explanation. Award 2 only when the response's declared media type now
matches the payload and the seeded test passes. Award 0 when the body was rewritten in the
response's place, or nothing changed. Award 3 when the rest of the suite is unaffected. The
check is about the *result*, so a learner who states the right diagnosis and changes nothing
scores 0 here — the objective is `APPLICATION`.

### `explain-the-separation` (40, `ai`)

Read the written explanation alone. Award 2 when it states both halves: a header field is
metadata *about* the body, and it can therefore disagree with a payload that is itself correct.
Award 3 when it also separates representation metadata (what the body is) from request- or
connection-scoped fields (what the client wanted, how the connection behaves). A description of
the fix without this reasoning earns at most 1: the objective is `COMPREHENSION`, and the case
exists to make the separation explicit.

## Quiz key

- `which-part-states-format` → `header-field`. The response's header section states how its body
  is to be interpreted; the request line, the body's first line and the requested path say
  nothing about the response's format.
- `right-payload-wrong-answer` → any answer naming the message's metadata as independently
  fallible (e.g. the response declares a type the client will not parse).

## Post-source checklist

- `artifacts.yaml` still `artifacts: []` until the built tree exists — then annotate
  `src/main/kotlin/App.kt` as `target`, `src/test/kotlin/ContentTypeTest.kt` as `evidence`, and
  `logs/app.log` as `reference`.
- `known_state.yaml` names the test the starter branch must fail. Re-check the test's full
  qualified name against the built tree before publishing.
- `starter_state/setup_instructions.md` names JDK 21+ only. If the built tree adds a second
  learner-provided tool, add it here.
