# Constraints

- The existing test must not be modified, renamed or deleted. It states the behaviour the case
  is about, and it is the evidence you were given.
- The endpoint's path and method stay as they are: `GET /orders`. Consumers depend on them and
  the ticket asks for no change to them.
- Do not add a second route that answers the same path.
- Keep the change to the service's code. No new runtime dependency is required to complete this
  case.
