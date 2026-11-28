# Node.js Interview Questions and Answers

A question-first revision guide for Node.js backend interviews. Try answering each question aloud before reading the answer. Examples use JavaScript or TypeScript where useful.

**Scope:** Node.js core, Express and API design, authentication and security, databases and caching, queues, GraphQL, TypeScript, testing, and production troubleshooting. The latter topics are backend ecosystem topics commonly discussed in Node.js interviews; they are not built-in Node.js APIs.

## How to use this README

1. First answer the **high-priority questions** without looking.
2. For each answer, explain what it is, why it matters, and one practical example.
3. Practise the coding prompts by writing the code yourself before checking a solution.
4. Revisit weak answers after 1, 3, 7, 14, and 30 days.

---

## 1. High-priority Node.js questions

### 1. What is Node.js?
Node.js is a JavaScript runtime that executes JavaScript outside the browser. It uses the V8 engine and provides server-side APIs for networking, files, processes, streams, and other system tasks. JavaScript is the language; Node.js is the runtime; Express is a framework.

### 2. Why is Node.js useful for backend services?
Its asynchronous I/O model is useful for services that spend much of their time waiting on databases, networks, or files. While an I/O operation is pending, Node.js can process other work. CPU-heavy synchronous JavaScript can still block the event loop, so Node.js is not automatically ideal for every workload.

### 3. Is Node.js single-threaded?
JavaScript normally runs on one main thread per Node.js process, but Node.js is not limited to one thread for all work. The OS handles many I/O operations, and libuv uses a worker pool for certain tasks. Worker threads and child processes can run work on additional threads or processes.

### 4. Explain the event loop.
The event loop coordinates when JavaScript callbacks run. Node starts asynchronous work, then runs its completion callback when that work is ready and the JavaScript thread can execute it. This lets one process manage many concurrent I/O operations without blocking on each one.

### 5. What is libuv?
libuv is a library used by Node.js for the event loop, asynchronous I/O, and a worker pool. Some filesystem, DNS, crypto, and compression operations may use that pool; exact implementation depends on the operation and platform.

### 6. What blocks the event loop?
Long synchronous work blocks it: CPU-heavy loops, large synchronous JSON processing, synchronous filesystem calls in request paths, or expensive regular expressions. Other requests, timers, and callbacks wait until the JavaScript thread becomes available.

### 7. How would you handle CPU-heavy work?
Profile and optimize it first. If the work remains CPU-intensive, move it to worker threads, a child process, or a separate service. Keep request handlers responsive and use bounded queues so the system does not accept unlimited work.

### 8. What is the difference between concurrency and parallelism?
Concurrency is managing multiple tasks whose progress overlaps. Parallelism is executing tasks at the same instant on different CPU cores. Node.js can manage concurrent I/O on its main thread; CPU work can run in parallel using worker threads or separate processes.

### 9. What is the difference between synchronous and asynchronous APIs?
A synchronous API blocks the current JavaScript execution until it completes. An asynchronous API lets the program continue and reports completion later, commonly through a callback, Promise, or event. Avoid synchronous I/O in a busy request path.

### 10. What are the event loop phases?
Node’s loop has phases for timers, pending callbacks, polling for I/O, check callbacks, and close callbacks, among other internal work. `setImmediate()` runs in the check phase. Exact ordering relative to timers can depend on context and Node version; avoid relying on one universal ordering.

### 11. Compare `process.nextTick()`, Promise callbacks, `setImmediate()`, and `setTimeout()`.
`process.nextTick()` runs after the current JavaScript operation before the loop continues. Promise reactions run as microtasks. `setImmediate()` runs in the check phase; `setTimeout()` runs after a minimum delay in the timers phase. Excessive `nextTick()` or microtask scheduling can starve I/O.

### 12. What is a callback, and what is callback hell?
A callback is a function passed to another function to run later. Deeply nested callbacks make control flow and error handling difficult; Promises and `async/await` usually make the sequence clearer.

### 13. What is a Promise?
A Promise represents an eventual result. It is pending, fulfilled, or rejected. Use `.then()` for fulfillment, `.catch()` for rejection, and `.finally()` for cleanup; `async/await` is syntax built around Promises.

### 14. How does `async/await` handle errors?
An `async` function always returns a Promise. `await` unwraps a fulfilled Promise or throws on rejection. A `try/catch` around the awaited expression handles that rejection.

### 15. What does `Promise.all()` do? Does it cancel sibling work?
It fulfills when all inputs fulfill and rejects when one rejects. It does **not** automatically cancel the other operations. Use cancellation support such as `AbortController` when the underlying work supports it.

### 16. What is the difference between `Promise.all`, `allSettled`, `race`, and `any`?
- `all`: all must fulfill; rejects on the first rejection.
- `allSettled`: waits for every input and returns each outcome.
- `race`: settles with the first input to settle.
- `any`: fulfills with the first fulfillment; rejects with `AggregateError` if all reject.

### 17. What is backpressure?
Backpressure occurs when a producer creates data faster than a consumer can process it. Streams signal when the destination is not ready for more data. Respecting backpressure prevents excessive buffering and memory growth.

### 18. What are Node.js streams?
Streams process data incrementally rather than requiring the entire payload in memory. The main types are Readable, Writable, Duplex, and Transform. They are useful for files, HTTP bodies, uploads, downloads, and pipelines.

### 19. What is the difference between `pipe()` and `pipeline()`?
`pipe()` connects streams and manages flow/backpressure. `pipeline()` also coordinates errors and completion across the chain, making it a safer default for many stream pipelines.

### 20. What is a Buffer?
A Buffer represents bytes. It is used for binary data such as file contents and network payloads. Text encoding converts between bytes and strings; character count and byte count can differ, especially with UTF-8.

### 21. What is EventEmitter?
`EventEmitter` is an in-process event pattern: code emits a named event and registered listeners react. Listeners run synchronously by default. Events are transient and process-local; they are not durable like SQS, RabbitMQ, or Kafka messages.

### 22. What should you know about EventEmitter errors and async listeners?
An emitted `'error'` event without a listener can throw and terminate normal execution. Standard `emit()` does not await Promises returned by async listeners, so rejected Promises need explicit handling. Remove listeners when their lifecycle ends.

### 23. What is the difference between CommonJS and ES Modules?
CommonJS uses `require()` and `module.exports`; ES Modules use `import` and `export`. A project's package configuration and file extensions determine how Node treats modules. Avoid mixing systems casually because interoperability has rules.

### 24. What are `process.argv`, `process.env`, and `process.cwd()`?
`process.argv` contains command-line arguments. `process.env` contains environment variables, represented as strings. `process.cwd()` is the process's current working directory, which depends on how the app was launched.

### 25. What is the difference between `process.cwd()` and `__dirname`?
`process.cwd()` is the launch directory. In CommonJS, `__dirname` is the directory of the current module. Use the one that matches the intended path behavior; do not assume the app is always started from its project root.

### 26. Why avoid `process.exit()` in normal request handling?
It terminates the process immediately and may interrupt pending work or cleanup. Prefer graceful shutdown: stop accepting traffic, finish or bound in-flight work, close connections, then let the process exit.

### 27. What is graceful shutdown?
On a termination signal, stop accepting new requests, allow active work to complete within a deadline, close database/message connections, and exit. Include a timeout so shutdown cannot wait forever.

### 28. What causes a memory leak in Node.js?
A leak occurs when references keep unneeded objects reachable. Typical causes include unbounded caches, retained request data, listeners never removed, timers never cleared, and growing queues. Diagnose with memory metrics, heap snapshots, and allocation profiling.

### 29. How would you investigate high memory usage?
Confirm the trend and correlate it with traffic or deployments. Inspect heap usage and snapshots, identify retained object types and retaining paths, then check caches, listeners, timers, queues, and large body handling. Validate a fix under representative load.

### 30. What is the difference between `uncaughtException` and an unhandled rejection?
An uncaught exception is a synchronous error that escaped its call stack. An unhandled rejection is a Promise rejection without a rejection handler. Neither should be silently ignored. Log safely and use a controlled shutdown/restart strategy if process state may be unreliable.

---

## 2. Node.js core APIs and HTTP

### 31. What are `fs` and `path` used for?
`fs` provides filesystem operations; `path` provides platform-aware path handling. Prefer Promise-based or callback-based filesystem APIs for asynchronous work. Use `path.join()` or `path.resolve()` instead of manually concatenating separators.

### 32. When is `readFileSync()` acceptable?
It may be reasonable for small, bounded work during startup or a command-line script. It is usually a poor fit inside a request handler because it blocks the JavaScript thread.

### 33. How do you create an HTTP server in Node.js?
Use `node:http` and `createServer()`. The request includes method, URL, headers, and a readable body stream. The response lets the handler set status and headers, write data, and finish with `end()`.

### 34. Why must a raw HTTP handler call `res.end()`?
It signals that the response is complete. If the response is never ended, the client may continue waiting and resources remain occupied.

### 35. How should a raw HTTP server parse a JSON request body?
Read the request stream in chunks, enforce a maximum byte size, check the content type, parse JSON inside error handling, then validate the parsed value. Do not concatenate an unlimited body into memory.

### 36. Why should you not trust the `Host` header?
The client controls request headers, including `Host`. Do not use it blindly to construct trusted absolute URLs or security decisions. Use configured trusted origins or validate against an allowlist.

### 37. How should a Node.js API handle a client disconnect during a stream?
Observe request/response close or abort signals, stop upstream work when possible, and release resources. Use cancellation-aware APIs where supported. Do not keep reading or producing a large response after the client is gone.

### 38. What is npm? What is `package.json`?
npm is a package manager and script runner commonly used with Node.js. `package.json` describes project metadata, scripts, dependencies, and configuration such as module type. Lock files pin dependency resolution for reproducible installs.

### 39. How do you manage environment configuration safely?
Load configuration centrally, validate required values at startup, parse numbers and booleans explicitly, and keep secrets in a secrets manager or secure environment injection. Never log credentials or commit them to source control.

---

## 3. Express and API architecture

### 40. What is Express?
Express is a web framework for Node.js. It provides routing and middleware abstractions over HTTP. It is not part of Node.js itself.

### 41. What is middleware in Express?
Middleware runs during the request-response lifecycle. It can inspect or modify the request/response, end the response, or pass control to the next middleware. Examples include parsing, authentication, validation, logging, and error handling.

### 42. What is the role of `next()`?
`next()` passes control to the next matching middleware. Calling `next(error)` passes an error to error-handling middleware. A handler should either send a response, pass control, or pass an error; it should not accidentally do multiple of these.

### 43. How should Express error handling work?
Use centralized error middleware after routes. Route handlers should forward failures to it; return a safe, consistent response and log diagnostic details internally. Express 5 forwards rejected handler Promises automatically; Express 4 generally needs explicit forwarding or a wrapper.

### 44. How do you organize a backend project?
A practical separation is routes for URL mapping, controllers for HTTP input/output, services for business rules, repositories/data-access code for persistence, and middleware for cross-cutting request behavior. Keep configuration and error mapping centralized. Avoid making every project follow a rigid folder template.

### 45. What belongs in a controller versus a service?
A controller translates HTTP requests and responses. A service implements business rules and should not depend on Express's `req` or `res`. This separation improves reuse and makes business logic easier to test.

### 46. What is the difference between authentication and authorization?
Authentication establishes who the caller is. Authorization checks what that caller may do. A valid login does not automatically grant access to every resource.

### 47. What is REST? Explain common HTTP methods.
REST is an architectural style for resource-oriented APIs. Common conventions: GET reads, POST creates or triggers processing, PUT replaces a resource, PATCH partially updates, and DELETE removes. Correct semantics and status codes matter, but exact API contracts should be explicit.

### 48. How do you design consistent API errors?
Return a stable error shape with a machine-readable code and a safe message, optionally a request ID. Use appropriate HTTP status codes. Keep stack traces, SQL details, secrets, and internal infrastructure information out of client responses.

### 49. How do you handle request IDs and logs?
Generate or validate a request ID at the edge, propagate it through logs and downstream calls, and use structured logs. Redact credentials, tokens, and sensitive payload fields. Request IDs help connect events without logging unnecessary personal data.

### 50. What is idempotency in an API?
An operation is idempotent if repeating it produces the same intended effect as performing it once. For retryable create/payment requests, an idempotency key can identify a logical operation; persist its state and result with appropriate concurrency protection.

### 51. How do you handle pagination?
Use bounded pagination. Offset pagination is simple but can become slow or inconsistent as data changes. Cursor pagination performs well for large datasets when the cursor is based on a stable, unique ordering, such as `(createdAt, id)`.

### 52. How do you prevent duplicate responses in Express?
Make each execution path send or end the response once. After sending a response, return or otherwise prevent further work from trying to respond again. Centralized error handling should check whether headers were already sent.

---

## 4. Authentication and security

### 53. What is a JWT?
A JSON Web Token is a signed token format that can carry claims. A signature lets the receiver detect modification; a JWT is not automatically encrypted. Do not put secrets or sensitive personal data in a readable token payload.

### 54. What should a server validate in a JWT?
Validate the signature using an allowed algorithm, issuer, audience, expiration, and any application-specific claims. Do not trust the token's header to choose an unsafe verification algorithm. Authorization still needs to check the requested resource and action.

### 55. Access token versus refresh token?
An access token is short-lived and sent with API requests. A refresh token is longer-lived and used to obtain a new access token. Protect refresh tokens, rotate them where appropriate, detect reuse, and support revocation.

### 56. What is refresh-token rotation and reuse detection?
On refresh, issue a new refresh token and invalidate the previous one. If a previously invalidated token is presented again, treat it as possible theft and revoke the token family or session according to the system's design.

### 57. Where should tokens be stored in a browser application?
The right choice depends on threat model and client architecture. HttpOnly, Secure cookies reduce JavaScript access to the token but require CSRF defenses for cookie-authenticated requests. Browser storage is accessible to injected JavaScript, so XSS prevention is critical. Explain the trade-offs instead of claiming one option is universally safe.

### 58. What is CSRF? How can it be mitigated?
Cross-site request forgery tricks a browser into sending an authenticated request using ambient credentials such as cookies. Mitigations include SameSite cookie settings, anti-CSRF tokens or custom headers, origin checks, and avoiding state-changing GET endpoints.

### 59. What is CORS?
CORS is a browser-enforced policy that controls whether web pages from one origin can read responses from another. Configure explicit trusted origins when credentials are involved; CORS is not authentication and does not protect APIs from non-browser clients.

### 60. How should passwords be stored?
Never store plaintext passwords or reversible encryption of passwords. Use a password hashing algorithm designed for this purpose, such as Argon2id, scrypt, or bcrypt, with appropriate parameters and unique salts. Use a mature library.

### 61. What makes password reset safe?
Use high-entropy, single-use, short-lived reset tokens; store a hash of the token where practical; avoid revealing whether an account exists; rate-limit requests; and invalidate relevant sessions or credentials after reset according to policy.

### 62. How do you prevent SQL injection?
Use parameterized queries or a correctly used ORM; never concatenate untrusted input into SQL. Validate and allowlist dynamic identifiers such as sort columns because query parameters generally cannot stand in for identifiers.

### 63. What security risks matter for file uploads?
Enforce size limits, validate content and allowed types, generate server-side names, prevent path traversal, store files outside executable paths, and scan or isolate risky content. Do not trust only the filename extension or client-supplied MIME type.

### 64. What is rate limiting?
Rate limiting bounds requests per identity or key over time to reduce abuse and protect capacity. Choose the key, limits, and response behavior based on the endpoint. In multi-instance systems, use a shared store or gateway-level control where needed.

---

## 5. Database, ORM, and caching questions

### 65. Why use database transactions?
Transactions group changes so they obey atomicity and consistency guarantees. Use one when multiple writes must succeed or fail together. Keep transactions focused and short; external network calls usually should not be held inside a database transaction.

### 66. What is an index, and what is its trade-off?
An index helps the database find or order rows more efficiently. It consumes storage and adds work to inserts, updates, and deletes. Add indexes based on query patterns and verify with the database's query plan.

### 67. What is the N+1 query problem?
It occurs when one query loads a list and then each item triggers another query, producing many round trips. Fix it with joins, bulk queries, eager loading, or batching such as DataLoader, depending on the data model.

### 68. What is an ORM? What are its trade-offs?
An ORM maps application objects to database records and can simplify common queries and migrations. It can also hide expensive queries or make complex SQL awkward. Understand generated SQL, transaction boundaries, indexes, and when to use raw parameterized SQL.

### 69. What is a database migration?
A migration is a versioned change to database schema or sometimes data. Production migrations should be reviewed, reversible where possible, and designed for rolling deployments. For breaking changes, use expand-and-contract: add compatible schema, deploy code, migrate data, then remove old schema later.

### 70. What is caching? What can go wrong?
Caching stores reusable results to reduce latency or load. Common risks are stale data, cache stampedes, unbounded memory, incorrect keys, and invalidation bugs. Define TTLs and invalidation rules; do not treat cache contents as the authoritative source unless designed that way.

### 71. What is Redis commonly used for?
Redis is an in-memory data store often used for caching, rate limiting, short-lived state, distributed locks with care, and queue infrastructure. Choose data structures and expirations deliberately; persistence and availability settings affect its guarantees.

### 72. What is a cache stampede?
A large number of callers simultaneously recompute an expired or missing cache entry. Mitigations include request coalescing, jittered TTLs, stale-while-revalidate, and controlled refresh locks.

---

## 6. Queues and distributed messaging

### 73. Why use a message queue?
A queue decouples producers from consumers, absorbs bursts, and allows work to be retried asynchronously. It adds eventual consistency and operational complexity, so callers must understand when work is complete and how failures are reported.

### 74. Compare SQS, RabbitMQ, and Kafka briefly.
SQS is a managed queue service with simple operational overhead and queue semantics. RabbitMQ is a broker with flexible routing and acknowledgment patterns. Kafka is a distributed event log designed for durable ordered partitions and replay within retention. Choose based on ordering, replay, routing, throughput, and operations—not popularity alone.

### 75. What is at-least-once delivery?
A message may be delivered one or more times. Consumers must be idempotent because a retry can repeat processing. Most practical queue workflows should assume duplicates are possible.

### 76. Does FIFO or deduplication guarantee exactly-once business effects?
No. Broker deduplication can reduce duplicate deliveries within defined limits, but failures between a business side effect and acknowledgment can still cause repeated work. Use idempotency keys, unique constraints, or deduplication records around the business operation.

### 77. What is a visibility timeout?
For systems such as SQS, a received message becomes temporarily invisible while a consumer processes it. If the consumer does not delete or acknowledge it before the timeout, it can become visible again. Set the timeout with processing duration and retry strategy in mind.

### 78. What is a dead-letter queue?
A DLQ stores messages that failed processing repeatedly or could not be handled. Monitor it, preserve enough metadata to diagnose issues, and define safe replay or remediation steps. A DLQ without monitoring is just hidden failure storage.

### 79. What is the transactional outbox pattern?
Write the business change and an outbox event in the same database transaction. A separate publisher reads the outbox and sends the event, then marks it delivered. This avoids losing an event between committing the database change and publishing externally; consumers still need idempotency.

### 80. How should retries be designed?
Retry only transient failures, use bounded attempts and exponential backoff with jitter, and avoid retry storms. Send permanent failures to a DLQ or failure workflow. Make processing idempotent before enabling retries.

### 81. How do you preserve message ordering?
Use a partitioning or message-group key that groups related messages, and ensure the consumer processes that group in order. Ordering can reduce parallelism, and retries or multiple consumers can affect observed order depending on the broker.

### 82. What is consumer idempotency?
It means processing the same logical message more than once does not apply the business effect more than once. A consumer can store a unique event/message ID or enforce a database uniqueness constraint in the same transaction as the business update.

---

## 7. GraphQL and TypeScript for Node backends

### 83. What is GraphQL?
GraphQL is a query language and execution model for APIs. A schema defines types and operations; resolvers fetch or compute requested fields. It can reduce over-fetching and under-fetching for clients, but needs careful authorization, complexity controls, and observability.

### 84. Query versus mutation versus subscription?
A query reads data, a mutation changes data, and a subscription delivers updates over a persistent connection or transport. Mutations can still have side effects, so authorization and idempotency remain important.

### 85. What is a resolver?
A resolver is a function that returns the value for a GraphQL field. Resolvers can call services or data sources. Keep business rules in reusable service code rather than duplicating them across resolvers.

### 86. What is the N+1 problem in GraphQL?
A list resolver may fetch many parent records, then each child resolver issues a separate query. Batch and cache related lookups per request using DataLoader or bulk database queries. DataLoader should usually be request-scoped when authorization or data visibility differs by user.

### 87. How do you secure a GraphQL API?
Authenticate the caller, authorize each sensitive object/action, validate inputs, limit query depth or cost, bound pagination, and avoid exposing internal errors. A single endpoint does not mean a single authorization check.

### 88. Does GraphQL always return HTTP 200?
No. HTTP status behavior depends on the server and whether the request could be parsed/executed, and GraphQL responses can contain both partial data and errors. Clients should inspect the GraphQL response's `errors` field as well as HTTP status.

### 89. What does TypeScript add to Node.js?
TypeScript provides static type checking and editor tooling during development. Types are erased at runtime, so incoming HTTP data still needs runtime validation. A type assertion does not validate untrusted JSON.

### 90. How do you validate request bodies in a TypeScript API?
Validate at runtime with a schema library or explicit checks, then use the validated result as the typed input to application logic. Keep the boundary type distinct from database entities and response types where their contracts differ.

### 91. What is the difference between `unknown` and `any`?
`any` disables most type checking for that value. `unknown` requires narrowing or validation before use, so it is safer for untrusted inputs and caught errors.

### 92. How should TypeScript API errors be typed?
Use a small set of application error types or error codes for expected failures, while allowing unexpected errors to reach centralized handling. Do not expose internal stack traces or database messages to clients.

---

## 8. Testing and production readiness

### 93. What is the difference between unit, integration, and end-to-end tests?
Unit tests isolate a small function or module. Integration tests verify multiple components together, such as an API and database. End-to-end tests exercise a broader user-facing flow through the running system. Use the level that gives useful confidence without excessive brittleness.

### 94. What should you test in an API endpoint?
Test success behavior, validation failures, authentication and authorization, missing resources, dependency failures, duplicate/idempotent requests, and response shape/status. Mock external boundaries when the test should isolate the endpoint; use integration tests for real database behavior.

### 95. What is dependency injection, and why is it useful for testing?
Dependency injection means passing dependencies into a component rather than constructing them internally. It makes the component easier to test with fakes or mocks and makes runtime dependencies explicit.

### 96. What is observability?
Observability uses logs, metrics, and traces to understand system behavior. For Node APIs, track request rate, latency, errors, event-loop delay, memory, dependency latency, queue age, and retry/DLQ counts. Correlate signals with request or trace IDs.

### 97. What should you do when a downstream dependency is slow?
Set connection and request timeouts, bound concurrency, use retries only for transient failures with backoff, and consider circuit breaking or graceful degradation. Avoid unbounded pending promises and retry loops that amplify an outage.

### 98. What is graceful degradation?
It is keeping essential behavior available when a non-critical dependency fails. For example, return core device state while temporarily omitting optional enrichment, if the product contract allows it. Make degraded behavior explicit and observable.

### 99. What are common causes of slow Node.js APIs?
Slow database queries, missing indexes, N+1 queries, downstream latency, event-loop blocking, large payloads, excessive serialization, connection-pool saturation, and unbounded concurrency. Measure per stage instead of guessing.

### 100. How do you debug a production issue?
Establish impact and timeline, inspect correlated logs/metrics/traces, identify the failing dependency or code path, mitigate safely, then find the root cause and add a regression check or alert. Avoid changing multiple variables at once without evidence.

---

## 9. Practical coding prompts

Practise these without looking up a solution first:

1. Implement a Promise-based `sleep(ms)` helper.
2. Write an Express async route that validates input and forwards errors.
3. Stream a large file to an HTTP response with correct error handling.
4. Implement a bounded concurrency worker for a list of tasks.
5. Build an idempotent queue consumer using a message ID and database uniqueness.
6. Implement a safe pagination parser with maximum page size.
7. Write a retry helper with a maximum attempt count and exponential backoff.
8. Group an array of records by a property using `reduce()`.
9. Write a function that removes duplicate objects by `id`.
10. Given slow API code, identify blocking work, N+1 queries, unbounded input, or missing timeout.

### Example: bounded JSON body reader for a raw HTTP server

```js
async function readJsonBody(req, maxBytes = 1_000_000) {
  const chunks = [];
  let totalBytes = 0;

  for await (const chunk of req) {
    totalBytes += chunk.length;
    if (totalBytes > maxBytes) {
      const error = new Error("Request body too large");
      error.statusCode = 413;
      throw error;
    }
    chunks.push(chunk);
  }

  const text = Buffer.concat(chunks).toString("utf8");
  try {
    return JSON.parse(text);
  } catch {
    const error = new Error("Invalid JSON");
    error.statusCode = 400;
    throw error;
  }
}
```

In a real API, also check content type, validate the parsed value against a schema, and ensure errors are mapped consistently.

### Example: idempotent consumer concept

```js
async function handleMessage(message, db) {
  await db.transaction(async (tx) => {
    const inserted = await tx.processedMessages.insertIfAbsent(message.id);
    if (!inserted) return; // Already handled.

    await tx.applyBusinessChange(message.payload);
  });
}
```

The uniqueness check and business update must be atomic in the same transactional boundary for this pattern to protect against concurrent duplicate deliveries.

---

## 10. Scenario questions for experienced backend interviews

### A. Your API latency increased after a release. How do you investigate?
Compare latency by route and dependency, inspect traces and query plans, check event-loop delay and CPU/memory, compare release changes, and mitigate the largest verified bottleneck. Do not assume the Node runtime itself is the cause.

### B. A queue message is processed twice. What do you do?
Assume at-least-once delivery. Add consumer idempotency around the business effect, investigate why acknowledgment or deletion did not happen, and keep bounded retries and DLQ visibility.

### C. The database update succeeds but the event is not published. How do you prevent this?
Use a transactional outbox: commit both the state change and an outbox record together, then publish asynchronously. Make the publisher and consumer retry-safe.

### D. A large upload crashes the service. What would you change?
Avoid buffering the whole upload in memory. Enforce limits, validate metadata, stream to storage with backpressure, handle aborts and errors, and monitor concurrent uploads and memory.

### E. A dependency outage causes a retry storm. How do you respond?
Bound concurrency, apply timeouts and exponential backoff with jitter, stop retrying permanent failures, and use circuit breaking or queueing where appropriate. Preserve enough capacity for health checks and essential operations.

### F. A user can access another user's record by changing an ID. What failed?
The API authenticated the user but did not authorize access to that specific resource. Add object-level authorization in the service/data access path and test cross-user access explicitly.

### G. How would you describe your Node.js experience in an interview?
Use a truthful project-specific answer: “I build backend APIs and event-driven services with Node.js and TypeScript. My work includes request validation, business logic, database and AWS integrations, asynchronous processing, error handling, and production troubleshooting. For example, I worked on [specific feature], where I [your contribution] and handled [specific challenge/result].” Replace bracketed parts with your actual experience and measurable outcomes only.

---

## 11. One-minute revision sheet

- **Node.js:** runtime, not language or framework.
- **Strength:** asynchronous I/O concurrency; CPU-heavy JS still blocks the event loop.
- **Event loop:** schedules callback execution; know phases at a high level and avoid brittle ordering claims.
- **Promises:** every async function returns a Promise; rejected `await` throws.
- **Streams:** process chunks; respect backpressure; prefer `pipeline()` for robust chains.
- **EventEmitter:** synchronous, in-process, transient; not a durable broker.
- **Buffers:** bytes; encoding maps bytes to text.
- **Express:** middleware and routing; centralized errors; keep controllers thin and services independent of HTTP.
- **Security:** validate at runtime, authorize each resource, parameterize SQL, protect tokens/secrets, limit request sizes.
- **Reliability:** timeouts, bounded concurrency, idempotency, bounded retries, DLQs, graceful shutdown.
- **Data:** indexes should match query patterns; inspect plans; avoid N+1; use transactions for related writes.
- **Messaging:** duplicates are possible; exactly-once business effects require application-level correctness.
- **Operations:** logs + metrics + traces; measure before optimizing.

## 12. Interview answer structure

For a concept question, answer in this order:

1. **Definition:** one clear sentence.
2. **Why it matters:** connect it to reliability, performance, or maintainability.
3. **Example:** give a real backend use case.
4. **Trade-off:** mention a limitation when relevant.

For a scenario question, use:

1. Clarify impact and constraints.
2. Check metrics/logs/traces and reproduce if safe.
3. State the likely failure boundary and verify it.
4. Mitigate, then fix the root cause.
5. Add a test, alert, or runbook step to prevent recurrence.

## 13. Spaced revision plan

| Review | What to do |
|---|---|
| Day 1 | Answer the 30 high-priority questions aloud without notes. |
| Day 3 | Revisit wrong answers; explain streams, event loop, and Promise errors. |
| Day 7 | Complete three coding prompts and two production scenarios. |
| Day 14 | Do a 25-minute mock interview across core Node, API design, and queues. |
| Day 30 | Rebuild the one-minute sheet from memory and revisit weak areas. |

**Pass check:** You can explain the event loop without saying Node runs all JavaScript in parallel, distinguish EventEmitter from a durable queue, describe stream backpressure, design safe API error handling, and explain why retries require idempotency.

## Source coverage and additions

The attached notes directly cover Node.js Days 31–35: Node core/process/npm/files, EventEmitter, streams and Buffers, raw HTTP, project structure, configuration, logging, and errors. This README extends that base with important backend interview topics from the wider study sequence and adds commonly expected completeness topics: JWT and refresh-token safety, API security, database and cache fundamentals, queue reliability, GraphQL, TypeScript runtime validation, testing, observability, and production scenarios. These additions are labeled by section and should be treated as companion backend topics rather than claims that every item appeared in the Days 31–35 notes.
