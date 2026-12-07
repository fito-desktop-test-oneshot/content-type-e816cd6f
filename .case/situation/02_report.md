# Ticket: the orders answer can't be read

**From:** Front-end team
**To:** Order service maintainers
**Priority:** High — the order list renders empty for every user

---

The order list screen stopped showing anything. Our client makes the call to your service, gets
a `200`, and then throws before it can render a row. We logged the response object on the way in
and it looks like a perfectly good payload — the orders are all there, ids and totals, valid
JSON as far as we can tell.

What we cannot do is make our HTTP client hand it to us as data. It comes back to us as text,
so the list code gets a string where it expects a list of orders, and the screen stays blank.

Our client is not doing anything exotic: it is the same fetch call the other two screens use
against the other two services, and those render fine. We have not changed it. Yours is the only
service whose answer we cannot consume.

We are not asking you to change what you send — the data is right, and we want those orders. We
are asking for an answer we can read.

**What we can offer:** our capture of one call, and the time of day (yesterday, 14:20). We cannot
share more than that, and we would rather not have to change our client for one service.

**Acceptance:** the order list renders again from the same client, with no change on our side.
