# Where you are

You have joined the team that maintains a small order service. It is one Kotlin file and one
test: a server that listens on port 7000, a single route for `/orders`, and a suite that asks
the service one question about the answer it gives.

The service is in production. Its consumer is a front-end that renders the order list, and as
far as anyone can tell the data it receives is the right data. Yesterday a message arrived from
the front-end team saying they cannot use the answer. Nothing in the service's logs shows an
error — every request was answered, and answered promptly.

Your first hour is the shape of most first hours on an inherited service: a report you did not
write, a suite you did not write, a file you have not read. The team has left the failing suite
for you deliberately. It is the shortest path from the report to the code, and it is the only
evidence anyone has produced so far.
