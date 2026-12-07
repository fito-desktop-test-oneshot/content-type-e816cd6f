# Starting state

You start from the order service as it runs in production today.

- `src/main/kotlin/App.kt` — the whole service: a server on port 7000 and one route for `GET
  /orders`. The route's handler builds the orders as a JSON array and sends it.
- `src/test/kotlin/ContentTypeTest.kt` — one test, `answers with a JSON media type`. It builds
  the same route, asks it for `/orders`, and checks how the answer describes what it carries. It
  fails today.
- `logs/app.log` — a few requests from production, recorded by the server.

The service starts and answers. Requests arrive, the server responds, and the orders come back
as JSON. The consumer still cannot use the answer.

The suite is the case's contract: whichever way you repair the service, `answers with a JSON
media type` must pass, and the rest of the suite must keep passing.
