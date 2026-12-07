# The wrong media type on a JSON response e816cd6f

A short diagnostic case about a JSON endpoint that answers with the wrong media type. The
learner reads the handler, finds where the response's content type is decided, and fixes it
so a client reads the body as JSON.

## Prerequisites

Reading a handler, and running the case's test.

Corrected in the live run e816cd6f: the introduction now names the service.
