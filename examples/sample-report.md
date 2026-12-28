> Sample only. "Tiffin Orders" is a made-up app with faults added on purpose to show what the skill reports.

# 32-point check: Tiffin Orders

28 December 2026 · Checked: code · Stack: Node.js and Express, PostgreSQL, plain HTML page, Docker

**Score: 8/100, At risk (critical points 15, 16, 17 and 26 fail).** 1 pass, 1 partial, 18 fail, 7 N/A, 5 not checked.

Passwords are stored safely, but the app is not ready to launch. A secret payment key is visible to every visitor, anyone can read every order without signing in, and the nightly backup saves nothing.

| Fast | Looks good | Secure | Scalable | Reliable |
|---|---|---|---|---|
| 13 | 0 | 17 | 0 | 0 |

## Fix first

1. **The secret Stripe key is in the public web page** (point 15). Anyone who views the page source can use it on your payment account. Replace the key in Stripe today, then use it only from the server. Effort: small.
2. **Search text goes straight into a database query** (point 17). A visitor could read or damage data through the search box. In `src/server.js:23`, pass the text as a parameter. Effort: small.
3. **Orders are open to everyone** (point 16). Nothing checks who is asking, so changing the number in the address shows another customer's order. Require sign-in and filter by the signed-in user. Effort: medium.
4. **Backups are thrown away** (point 26). The nightly job writes the copy to a temporary machine that is then deleted. Save it to separate storage and practise a restore. Effort: small.
5. **Sign-in has no attempt limit** (point 18). Someone can keep guessing passwords. Limit attempts by account and IP address. Effort: small.

## Ratings

### Fast

| # | Check | Rating | Evidence | Fix |
|---|---|---|---|---|
| 1 | Redis caching | N/A | One small menu query, with no sign that it is slow. `redis` is loaded at `src/server.js:5` but never used | |
| 2 | Debounce search | Fail | `web/index.html:5` sends a request on every key press | Wait 300 ms and cancel the earlier request |
| 3 | Lazy-load images | Fail | `web/index.html:2` loads all three photos at once | Add `loading="lazy"` below the first screen |
| 4 | WebP photos | Not checked | The page asks for `.jpg` files, but they are not in the folder | |
| 5 | Paginate API | Partial | `src/server.js:27` returns the oldest 200 orders and hides newer ones. The menu at line 23 has no limit | Sort newest first and add pages |
| 6 | Fix N+1 queries | Fail | `src/server.js:28` runs one query per order, up to 200 | Load all items with one query |
| 7 | Brotli compression | Not checked | `compression` is in `package.json` but never used. The host may add it | |

### Looks good

| # | Check | Rating | Evidence | Fix |
|---|---|---|---|---|
| 8 | Skeleton loaders | Fail | The menu area is blank until data arrives, `web/index.html:5` | Show placeholder rows |
| 9 | Optimistic UI | N/A | No small, reversible actions. Orders should wait for the server | |
| 10 | No layout shifts | Not checked | Images have no width or height, but a browser is needed to measure the effect | |
| 11 | Responsive layouts | Fail | The menu is fixed at 900 px wide and zoom is blocked, `web/index.html:1` | Use a fluid width and remove `maximum-scale` |
| 12 | Empty states | Fail | A search with no match leaves a blank area, `web/index.html:5` | Say "No dishes found" and offer the full menu |
| 13 | Page transitions | N/A | There is one page | |

### Secure

| # | Check | Rating | Evidence | Fix |
|---|---|---|---|---|
| 14 | Argon2id passwords | Pass | bcrypt at cost 12, `src/server.js:12`, which is an accepted method | |
| 15 | API keys on server | Fail | Stripe secret key starting `sk_l` in `web/index.html:4`, also in Git history | Replace the key, then move it to the server |
| 16 | RBAC | Fail | No sign-in or ownership check at `src/server.js:26` and `:31` | Check the user on every order route |
| 17 | No SQL injection | Fail | Search text is joined into the query, `src/server.js:23` | Use a query parameter |
| 18 | Rate limiting | Fail | No limiter found on login, sign-up or orders | Limit login first |
| 19 | Secure cookies | Fail | `httpOnly: false`, with no `secure` or `sameSite`, `src/server.js:9` | Set all three |

### Scalable

| # | Check | Rating | Evidence | Fix |
|---|---|---|---|---|
| 20 | Horizontal scaling | N/A | One small server is enough for now. Point 22 must be fixed before adding a second | |
| 21 | Job queue | Fail | The customer waits while the SMS is sent, `src/server.js:37`, and a failed SMS is lost | Send it in the background with retries |
| 22 | Stateless servers | Fail | Sign-ins are kept in the server's memory, `src/server.js:9`, so a restart signs everyone out | Keep sessions in PostgreSQL |
| 23 | Load balancing | N/A | One server | |
| 24 | Circuit breakers | N/A | One outside service. A time limit is enough (point 29) | |
| 25 | Idempotency keys | Fail | A double tap creates two orders, `src/server.js:36` | Send a unique key with each order |

### Reliable

| # | Check | Rating | Evidence | Fix |
|---|---|---|---|---|
| 26 | Automated backups | Fail | `scripts/backup.sh` writes to `/tmp` on a temporary machine, and skips without an error if its setting is missing | Upload the copy and fail loudly |
| 27 | Structured logs | Fail | The only log line is "up", `src/server.js:40` | Add a JSON logger and an error tracker |
| 28 | OpenTelemetry | N/A | One backend | |
| 29 | API timeouts | Fail | No time limit on the SMS call, `src/server.js:37`, or the search, `web/index.html:5` | Add `AbortSignal.timeout(10000)` |
| 30 | Integration tests | Fail | The test command only prints "no tests" | Test placing an order first |
| 31 | Auto rollbacks | Not checked | No deploy settings in the folder | |
| 32 | Monitor p95 | Not checked | Nothing in the code. It may be set up at the host | |

## Not checked

- Points 4, 7 and 10: the live link
- Points 31 and 32: access to the hosting dashboard

## Also noticed

- The server accepts the order total sent by the browser, `src/server.js:36`, so a customer could set their own price. Work it out on the server.
- Dish names are written into the page as HTML, `web/index.html:5`, so a harmful name could run a script. Write them as text.

---
Checked with the [32-Point Check](https://labs.riwaazo.com) by Riwaazo Labs. This is a quick review, not a penetration test or a guarantee.
