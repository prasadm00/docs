# 30 days of backend interview practice

31 December 2026 to 29 January 2027 · Pune time · 30 consecutive days

**Daily commitment** 3 hours 30 minutes of focused work plus breaks. Add the frontend hour when you have time. The month includes 60 hours of interviewing, 30 of practical exercises and 15 of recall and feedback.

[Calendar](#calendar) · [Interview prompt](#interview-prompt) · [PostgreSQL data](#postgresql-data) · [Skill map](#skill-map) · [Checkpoints](#checkpoints)

## Daily routine

| Time in IST | Block | What to do |
|---|---|---|
| 08:00–08:15 | Recall | Take up to five minutes per due day. Answer its saved question without notes. On Day 1 record your baseline explanation of a closure and a nested copy. |
| 08:15–09:15 | Interview, first hour | Use the first three rounds. Start with a direct answer, then give a mechanism and an example. Keep your own timer. |
| 09:25–10:25 | Interview, second hour | Use the final three rounds. Introduce a failure and a trade-off. Finish with your actual contribution and one retry. |
| 10:35–11:35 | Hands-on practice | Spend 40 minutes building the main task and 20 on the drill. Start from memory. Keep a failing input and a passing result. |
| 11:35–11:50 | Debrief | Save the score, one missed question and the correction. Record a 90-second answer. Select Done for finished work only. |
| 12:00–13:00 | Optional frontend | Learn for 10 minutes, build for 35 and explain or demo for 15. Use one React and TypeScript device dashboard throughout. |

If work runs late, skip the optional hour first. Split the mock into two 60-minute calls on the same topic. If a day is missed, move the unfinished session to the next free slot. Keep missed work visible. Avoid doubling the next interview.

Use the Daily sheet for completion, score and one question to retry. Record a correction on Recall. Mark a review Done after answering without notes. Practice contains the tasks and completion checks. Frontend tracks the optional hour separately. If you change the workbook start date, follow the day numbers in this guide.

## Calendar

| Day | Date | Interview topic | Drill |
|---|---|---|---|
| [01](#day-01) | Thu, 31 Dec 2026 | JavaScript values and closures | DSA |
| [02](#day-02) | Fri, 01 Jan 2027 | JavaScript asynchronous execution | Coding |
| [03](#day-03) | Sat, 02 Jan 2027 | TypeScript at API boundaries | Coding |
| [04](#day-04) | Sun, 03 Jan 2027 | Node.js runtime and performance | DSA |
| [05](#day-05) | Mon, 04 Jan 2027 | Node.js streams and resource safety | Coding |
| [06](#day-06) | Tue, 05 Jan 2027 | Express and REST API design | Coding |
| [07](#day-07) | Wed, 06 Jan 2027 | Jest testing and debugging | Coding |
| [08](#day-08) | Thu, 07 Jan 2027 | SQL querying and relational design | SQL |
| [09](#day-09) | Fri, 08 Jan 2027 | SQL transactions and persistence | SQL |
| [10](#day-10) | Sat, 09 Jan 2027 | MongoDB document design | DSA |
| [11](#day-11) | Sun, 10 Jan 2027 | Redis caching and coordination | Coding |
| [12](#day-12) | Mon, 11 Jan 2027 | Login, sessions and API security | SQL |
| [13](#day-13) | Tue, 12 Jan 2027 | Google OAuth and account linking | Coding |
| [14](#day-14) | Wed, 13 Jan 2027 | GraphQL and AppSync | SQL |
| [15](#day-15) | Thu, 14 Jan 2027 | AWS Lambda and API Gateway | Coding |
| [16](#day-16) | Fri, 15 Jan 2027 | DynamoDB access patterns | Coding |
| [17](#day-17) | Sat, 16 Jan 2027 | AWS asynchronous messaging | DSA |
| [18](#day-18) | Sun, 17 Jan 2027 | Kafka and stream processing | Coding |
| [19](#day-19) | Mon, 18 Jan 2027 | AWS infrastructure and security | SQL |
| [20](#day-20) | Tue, 19 Jan 2027 | Git and GitHub Actions | DSA |
| [21](#day-21) | Wed, 20 Jan 2027 | Docker and infrastructure as code | Coding |
| [22](#day-22) | Thu, 21 Jan 2027 | AWS IoT Core and MQTT | DSA |
| [23](#day-23) | Fri, 22 Jan 2027 | Device registration and provisioning | SQL |
| [24](#day-24) | Sat, 23 Jan 2027 | Device certificate rotation | Coding |
| [25](#day-25) | Sun, 24 Jan 2027 | Device synchronization and profiles | SQL |
| [26](#day-26) | Mon, 25 Jan 2027 | Alerts, AppSync and mobile push | Coding |
| [27](#day-27) | Tue, 26 Jan 2027 | Stripe payments and the outbox | SQL |
| [28](#day-28) | Wed, 27 Jan 2027 | Production reliability and incident response | Coding |
| [29](#day-29) | Thu, 28 Jan 2027 | System design for IoT telemetry | DSA |
| [30](#day-30) | Fri, 29 Jan 2027 | System design for orders and inventory | SQL |

## Interview prompt

Copy this prompt with the day card. Set two 60-minute timers and pause between rounds three and four.

```text
Act as my interviewer for a backend engineer with about four years of experience. Use only the day card I paste below for today’s topic. Ask one question at a time and wait until I finish. Use the six timed rounds in order. Expand each with follow-ups and a new example. Aim for 12–18 exchanges in 120 minutes. I will keep time and say “next round” when needed.

After each answer, briefly explain what I got right, what was missing, the technical correction and a stronger way to say it. Give a small hint first if I am stuck. Ask me to retry a weak answer once, then continue. Do not ask whether to proceed. Challenge unsupported claims. Separate what I built from what I would propose. Keep the separate practical assignment unsolved.

At the end, score the original attempts on accuracy, mechanics, application, failure handling and clarity, each from 0 to 2. Give one exact question to repeat, a corrected answer, one test to prove it and the next review dates. Start with the first question only.
```

| Minutes | Round |
|---|---|
| 00–10 | Explain the problem in plain English. Give one concrete input and expected result. |
| 10–30 | Work through the mechanism. Ask for a prediction or a drawing before revealing hints. |
| 30–60 | Do two technical follow-ups and a short code, query, diagram or debugging exercise. |
| 60–80 | Introduce a failure, a duplicate or a changed requirement. Ask for recovery and evidence. |
| 80–105 | Compare two designs. Probe correctness, security, testing, observability and cost. |
| 105–120 | State your personal role. Retry the weakest answer, score the original attempt and record one fix. |

Score accuracy, mechanics, application, failure handling and clarity separately. Give 0 for missing or incorrect, 1 for partial or prompted, 2 for correct and independent. Add the five marks. An 8–10 is strong only if you can also demonstrate the task without a critical error. For 6–7 retry the weak point. For 0–5 repeat the core exercise.

## PostgreSQL data

Create a new disposable PostgreSQL database named revision30. Run this script once in its query editor. In every new connection run SET search_path TO prep30; before querying. Use this fixture only for the SQL drills. Keep your practice API separate.

```sql
CREATE SCHEMA IF NOT EXISTS prep30;
SET search_path TO prep30;
CREATE TABLE users(id int PRIMARY KEY, email text);
CREATE TABLE orders(id int PRIMARY KEY, user_id int REFERENCES users,
  status text, amount int, created_at date);
CREATE TABLE payments(id int PRIMARY KEY, order_id int REFERENCES orders,
  status text, amount int);
CREATE TABLE employees(id int PRIMARY KEY, dept text, salary int);
CREATE TABLE devices(id int PRIMARY KEY, serial text UNIQUE, internal_id text UNIQUE);
CREATE TABLE readings(id int PRIMARY KEY, device_id int REFERENCES devices,
  at_ms int, val int);
CREATE TABLE stock(id int PRIMARY KEY, qty int CHECK(qty >= 0));
CREATE TABLE outbox(order_id int PRIMARY KEY REFERENCES orders, kind text);
CREATE TABLE activity_log(id int PRIMARY KEY, created_at date);
INSERT INTO users VALUES (1,'a@demo.test'),(2,'b@demo.test'),
  (3,' B@demo.test '),(4,NULL),(5,'c@demo.test');
INSERT INTO orders VALUES (11,1,'paid',100,'2026-01-02'),
  (12,1,'paid',200,'2026-01-02'),(13,2,'pending',70,'2026-01-03'),
  (14,3,'paid',80,'2026-01-04'),(15,4,'failed',10,'2026-01-05');
INSERT INTO payments VALUES (1,11,'succeeded',100),(2,12,'succeeded',200);
INSERT INTO employees VALUES (1,'Eng',100),(2,'Eng',90),(3,'Eng',90),(4,'Ops',80);
INSERT INTO devices VALUES (1,'A','a1'),(2,'B','b1'),(3,'C','c1');
INSERT INTO readings VALUES (101,1,10,23),(102,1,10,0),(103,2,20,8);
INSERT INTO stock VALUES (1,1);
INSERT INTO activity_log VALUES (1,'2025-12-31'),(2,'2026-01-01');
```

Use BEGIN and ROLLBACK for changes unless the exercise requires a commit. Day 9 needs two sessions. Start at qty = 1, run a conditional decrement in each and commit the first. After both sessions finish, restore stock with UPDATE stock SET qty = 1 WHERE id = 1. Use 2026-01-01 as the exclusive cutoff on Day 19. Only log 1 qualifies.

### Local project

Use a private local folder for code, tests, SQL and sketches. Start with Node.js, npm, Git and a TypeScript project with strict mode. Add Express, validation, Jest and Supertest as needed. Keep telemetry and payment examples synthetic. If you cannot run a tool, save a mock, label what remains unverified and schedule a real check.

---

## Day 01

### JavaScript values and closures

Thu, 31 Dec 2026 · Reference after practice · JS 001–035, 071–106

- [ ] **15 min recall** · Baseline
- [ ] **120 min interview** · Use the six rounds below.

ES6+, execution context, hoisting, TDZ, var/let/const, lexical scope, closures, this, arrow functions, call/apply/bind, prototypes, equality, spread, destructuring, Map and Set.

1. **00–10 min**  What survives after a function returns?
2. **10–30 min**  Predict a loop of three delayed logs using var, then let. Why?
3. **30–60 min**  Why does extracting an object method change its receiver?
4. **60–80 min**  A copied address changes the original. Draw both references and fix the update.
5. **80–105 min**  How would you deduplicate 10,000 readings without losing valid zero values?
6. **105–120 min**  Explain a transformation you owned. Where did validation happen?

- [ ] **40 min primary task** · Write latestByDevice(rows) using a Map. Input A at 3 with value 0, A at 1 with value 5 and B at 2 with value 8. Keep the first on equal timestamps. Do not mutate input.
- [ ] **20 min DSA drill** · Find the first unique character in “swiss” and “aabb”. Explain two passes and extra space.

**Completion check** · Expect A=0, B=8 and w, null. Add an empty list and a timestamp tie. Explain why spreading the outer array alone cannot isolate nested data.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Semantic HTML5

- [ ] Build a dashboard with header, main, labelled search, table headings and a real button. **Explain aloud** · Why use a button instead of a clickable div?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 02

### JavaScript asynchronous execution

Fri, 01 Jan 2027 · Reference after practice · JS 036–051, 107–116, 181–185

- [ ] **15 min recall** · D01
- [ ] **120 min interview** · Use the six rounds below.

Callbacks, inversion of control, Promise states and chaining, async/await, thenables, tasks and microtasks, combinators, cancellation, bounded concurrency and retries.

1. **00–10 min**  When does a Promise executor run?
2. **10–30 min**  Trace sync A, timer B, Promise C, microtask D, sync E. Then add an await.
3. **30–60 min**  Why does async forEach finish early? Compare sequential and parallel variants.
4. **60–80 min**  A request times out yet the server still writes. What did Promise.race actually do?
5. **80–105 min**  Which combinator fits independent push recipients? What would cap concurrency?
6. **105–120 min**  Explain a retry bug. Where must await, delay and the final throw go?

- [ ] **40 min primary task** · Implement retry(run, maxAttempts, shouldRetry) with an injected sleep. Simulate two 503 failures followed by success. A 400 must stop immediately. Never sleep after the final attempt.
- [ ] **20 min Coding drill** · Process six fake sends with at most two in flight. Record peak concurrency and preserve input order.

**Completion check** · Baseline log order A E C D B. Three allowed attempts give two waits. One permanent failure gives none. Prove peak active work stays at two or fewer.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · CSS3 layout

- [ ] Style the list with the box model, spacing, specificity and visible focus. Compare block, inline and flex. **Explain aloud** · Why does a width rule overflow its parent?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 03

### TypeScript at API boundaries

Sat, 02 Jan 2027 · Reference after practice · TS workbook 02–16

- [ ] **15 min recall** · D02
- [ ] **120 min interview** · Use the six rounds below.

Strict mode, inference, primitive types, type aliases and interfaces, generics, constraints, unions, narrowing, unknown, never, readonly, optional fields, utility types, typed errors and DTOs.

1. **00–10 min**  What survives TypeScript compilation?
2. **10–30 min**  Type a nullable event body and optional authorizer. Why use string over String?
3. **30–60 min**  How do you narrow unknown JSON before using it? Compare Zod, Joi and a type guard.
4. **60–80 min**  What happens if a valid JSON body is null or an array?
5. **80–105 min**  Design a generic Result type with exhaustive handling. Where do Pick and Omit help?
6. **105–120 min**  Explain an API contract mismatch you caught or a test you would add.

- [ ] **40 min primary task** · Rebuild createDevice(event, store) under strict mode. Parse once, trim name and deviceId, use the trusted owner, then call createIfAbsent. Distinguish missing identity, malformed input and duplicate ID.
- [ ] **20 min Coding drill** · Implement a generic indexBy<T, K> with a key selector. Document whether duplicates replace or reject.

**Completion check** · Type-check without any. With the practice contract expect 401, 400, 409 and 201. Never call the store on invalid input. Check that a supplied ownerId cannot change ownership.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Responsive design

- [ ] Use Flexbox for actions and Grid for cards. Check 360 px and 1280 px layouts with a long serial number. **Explain aloud** · When would you choose Grid over Flexbox?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 04

### Node.js runtime and performance

Sun, 03 Jan 2027 · Reference after practice · Node 31–35, JS 044–050 and 125–140

- [ ] **15 min recall** · D03, D01
- [ ] **120 min interview** · Use the six rounds below.

V8, libuv, OS networking, thread pool, event-loop phases, process.nextTick, setImmediate, CommonJS, ES modules, package.json, npm scripts, module caching, worker threads and processes.

1. **00–10 min**  What does single-threaded mean for Node.js?
2. **10–30 min**  Trace a network read and a file read. Which parts can use a worker pool?
3. **30–60 min**  How can CommonJS and ESM scheduling differ? Where do module globals persist?
4. **60–80 min**  A CPU loop delays unrelated requests. Why does wrapping it in async fail?
5. **80–105 min**  Choose between a worker pool, multiple processes and a queue-backed service.
6. **105–120 min**  Describe how you would prove event-loop blocking with latency and CPU evidence.

- [ ] **40 min primary task** · Create an HTTP /health route. Time a small bounded calculation on the main thread, then run it in a worker. Send repeated health requests during both runs. Record delay and worker startup cost.
- [ ] **20 min DSA drill** · Implement a queue with two stacks. Enqueue A and B, dequeue, enqueue C, drain. Explain amortized cost.

**Completion check** · Show the trace and measured timings even if the worker loses on small inputs. Explain queueing overhead. Queue output is A, B, C.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Tailwind CSS

- [ ] Rebuild the cards with utilities for spacing, typography, breakpoints, hover and focus states. **Explain aloud** · How do you avoid repeated utility lists?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 05

### Node.js streams and resource safety

Mon, 04 Jan 2027 · Reference after practice · Node 32–35, JS 059 and 133–140

- [ ] **15 min recall** · D04, D02
- [ ] **120 min interview** · Use the six rounds below.

Buffers, binary data, EventEmitter, fs and path, readable, writable, duplex, transform, highWaterMark, drain, pipe, pipeline, aborts, garbage collection and graceful shutdown.

1. **00–10 min**  Why stream an S3 download to an HTTP client?
2. **10–30 min**  What does write(false) mean and which object emits drain?
3. **30–60 min**  Compare a socket, file copy and compression stream. Which is a Transform?
4. **60–80 min**  A client disconnects halfway through a large response. What gets cleaned up?
5. **80–105 min**  How do you separate a heap leak from growing buffers, listener retention or slow consumers?
6. **105–120 min**  Explain a SIGTERM shutdown sequence with a deadline and a stuck request.

- [ ] **40 min primary task** · Use stream/promises.pipeline with synthetic chunks and a delayed writable. Count bytes. Inject a sink error after chunk three. Verify rejection and teardown instead of reading an entire file.
- [ ] **20 min Coding drill** · Create an EventEmitter listener, register it once and remove it. Demonstrate why binding the same method twice can break cleanup.

**Completion check** · Show byte totals, a failed run and a listener count returning to baseline. Explain why a buffering threshold alone cannot cap process memory.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Browser JavaScript

- [ ] Use event delegation for row actions and compare target with currentTarget. Handle a nested icon click. **Explain aloud** · How do preventDefault and stopPropagation differ?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 06

### Express and REST API design

Tue, 05 Jan 2027 · Reference after practice · Node interview bank 02–04, TS workbook 08–14

- [ ] **15 min recall** · D05, D03
- [ ] **120 min interview** · Use the six rounds below.

HTTP verbs, headers, status codes, router/controller/service/repository, middleware order, input validation, CORS, pagination, versioning, idempotency, body limits and centralized errors.

1. **00–10 min**  What makes an API resource-oriented?
2. **10–30 min**  Trace a request from parsing through validation, authorization, service and error middleware.
3. **30–60 min**  Compare POST, PUT, PATCH and DELETE when a client retries.
4. **60–80 min**  How should an oversized upload, invalid JSON or duplicate ID be reported?
5. **80–105 min**  Design a paginated device list with stable sorting and per-owner access.
6. **105–120 min**  How did you agree on a contract change with a mobile or QA team?

- [ ] **40 min primary task** · Extend Day 3 into an in-memory Express API. Add POST /devices, GET list and detail, PATCH name and DELETE by ID. Use a test identity adapter. Reuse validation and one error handler.
- [ ] **20 min Coding drill** · Create a client smoke test that creates, reads, renames, deletes and reads again. Add a second owner.

**Completion check** · Expect 201, 200, 200, 204 then 404. A different owner cannot see or change the record. Document the chosen 403 or concealed 404 policy.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · React components

- [ ] Create DeviceList and DeviceRow in React with TypeScript. Render a mock array using stable keys. **Explain aloud** · What breaks when an array index is the key?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 07

### Jest testing and debugging

Wed, 06 Jan 2027 · Reference after practice · Node bank 08–10, JS 117–124

- [ ] **15 min recall** · D06, D04
- [ ] **120 min interview** · Use the six rounds below.

Unit, integration, contract and end-to-end tests, mocks, spies, stubs, async assertions, fake timers, fixtures, test isolation, coverage and regression tests.

1. **00–10 min**  Where should a device creation rule be tested?
2. **10–30 min**  What should a repository mock return on duplicate insertion?
3. **30–60 min**  Why might a test pass even though an async operation rejects?
4. **60–80 min**  A timer test sometimes fails in CI. How would you reproduce it?
5. **80–105 min**  Choose tests for validation, unauthorized access, cross-owner access and a failed dependency.
6. **105–120 min**  Describe a defect you caught. What did you personally change to prevent recurrence?

- [ ] **40 min primary task** · Write Jest service tests and Supertest route tests for Day 6. Include one success, duplicate, null body, missing identity, cross-owner read and storage failure. Use a fresh store per test.
- [ ] **20 min Coding drill** · Test Day 2 retry with fake timers. Check attempt count and no delay after a final failure. Restore real timers.

**Completion check** · Demonstrate one intentionally broken assertion turning red, then restore the fix. Run twice. Save the test names and the failing input.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Props and state

- [ ] Build a typed search input with useState. Derive the filtered list during render and lift the query to the parent. **Explain aloud** · When is derived state redundant?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 08

### SQL querying and relational design

Thu, 07 Jan 2027 · Reference after practice · DB 41–44 and 47, SQL fixture

- [ ] **15 min recall** · D07, D05, D01
- [ ] **120 min interview** · Use the six rounds below.

PostgreSQL and MySQL, primary, composite, foreign and unique keys, constraints, normalization, many-to-many relations, NULL, joins, grouping, HAVING, subqueries, CTEs and windows.

1. **00–10 min**  Model customers, orders and order items. Where does quantity belong?
2. **10–30 min**  Why does filtering the right table in WHERE sometimes remove zero-order users?
3. **30–60 min**  Compare COUNT(*), COUNT(id), WHERE, HAVING and NOT EXISTS.
4. **60–80 min**  A join to order items doubles revenue. How do you correct the grain?
5. **80–105 min**  Return the newest paid order per user when timestamps tie. Compare ROW_NUMBER and DENSE_RANK.
6. **105–120 min**  Explain one schema trade-off between normalized and denormalized data.

- [ ] **40 min primary task** · Load the guide’s SQL fixture. Return every user with paid count and paid total, users with no orders, then latest paid order per user using a CTE and ROW_NUMBER. Repeat one using a correlated subquery.
- [ ] **20 min SQL drill** · Return the second distinct salary per department, including ties. State whether departments missing a second salary appear.

**Completion check** · Five users must appear. User 1 has two paid orders worth 300. User 5 has no order. Newest paid IDs are 12 and 14. Engineering has two people tied at 90.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Forms and validation

- [ ] Add a controlled device form. Inline errors must be associated with their fields. Keep valid values after an error. **Explain aloud** · When is an uncontrolled input simpler?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 09

### SQL transactions and persistence

Fri, 08 Jan 2027 · Reference after practice · DB 45–47, Data 52–53, SQL fixture

- [ ] **15 min recall** · D08, D06, D02
- [ ] **120 min interview** · Use the six rounds below.

ACID, isolation, row locks, deadlocks, MVCC, composite and covering indexes, EXPLAIN ANALYZE, keyset pagination, connection pools, Prisma, Sequelize, migrations and SQL parameters.

1. **00–10 min**  What can go wrong in a read-then-write stock check?
2. **10–30 min**  Explain isolation anomalies and a consistent lock order. How should a victim retry?
3. **30–60 min**  Read a query plan. When can a sequential scan beat an index?
4. **60–80 min**  Two users reserve the final unit. Show the exact update and affected-row check.
5. **80–105 min**  How would Prisma map the relationship, avoid N+1 and run a transaction? Compare Sequelize.
6. **105–120 min**  Describe a backward-compatible schema rollout, backup and restore check.

- [ ] **40 min primary task** · Use two local database sessions against the shared stock table. Reserve one unit using a guarded UPDATE. Commit one session, check the other, then reset the fixture. Sketch the equivalent Prisma transaction.
- [ ] **20 min SQL drill** · Create an index on orders(user_id, created_at DESC, id DESC). Compare a latest-order plan before and after. Write a keyset predicate.

**Completion check** · Exactly one reservation succeeds. Stock stays at zero. A tiny dataset may still scan. Explain write cost, parameterization and why a provider call stays outside the transaction.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · React effects

- [ ] Load the device list in useEffect. Track loading, empty, success and failure, and clean up on unmount. **Explain aloud** · What causes an effect to rerun indefinitely?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 10

### MongoDB document design

Sat, 09 Jan 2027 · Reference after practice · DB 48, Data 49

- [ ] **15 min recall** · D09, D07, D03
- [ ] **120 min interview** · Use the six rounds below.

Document structure, CRUD, ObjectId, embedding vs referencing, schema validation, arrays, aggregation, compound and multikey indexes, replication, sharding, consistency and transactions.

1. **00–10 min**  When would a device document fit better than relational tables?
2. **10–30 min**  Design a site with devices and unbounded telemetry. What should be separate?
3. **30–60 min**  Walk through match, sort, group, project and lookup. Which stages can reduce work?
4. **60–80 min**  A nested history array grows on every update. What fails first?
5. **80–105 min**  Choose an index and shard key for device history. Which key could become hot?
6. **105–120 min**  Explain a use case for a transaction and a case where one atomic update is enough.

- [ ] **40 min primary task** · Create a local readings collection or a JSON test double. Seed A at 1 and 3 and B at 2. Write insert, filtered read, update, delete and a latest-per-device aggregation. Include a tie-breaker.
- [ ] **20 min DSA drill** · Use a hash map to count alert types, then return the two most frequent. Break equal counts alphabetically.

**Completion check** · Obtain A at 3 and B at 2 before deletion. Compare the aggregation with Day 1. Label unexecuted database syntax if using a test double.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · React API integration

- [ ] Replace fixture reads with fetch. Check response.ok, abort stale requests and expose a retry button. **Explain aloud** · How would you prevent an older response from winning?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 11

### Redis caching and coordination

Sun, 10 Jan 2027 · Reference after practice · Data 50–51, JS 138, 189 and 198

- [ ] **15 min recall** · D10, D08, D04
- [ ] **120 min interview** · Use the six rounds below.

Cache-aside, TTL, invalidation, eviction, stampedes, stale reads, hot keys, strings, hashes, sorted sets, atomic increments, WATCH and MULTI, persistence and rate limits.

1. **00–10 min**  When is caching a poor choice?
2. **10–30 min**  Draw cache hit, miss, database failure and update paths for a device profile.
3. **30–60 min**  How can a slow reader repopulate stale data after invalidation?
4. **60–80 min**  A popular key expires and hundreds of clients miss. How would you limit duplicate reads?
5. **80–105 min**  Compare per-process throttling with shared counters. Where must expiry be atomic?
6. **105–120 min**  What hit rate, latency and staleness evidence would justify the cache?

- [ ] **40 min primary task** · Wrap the Day 6 read in cache-aside. Use Redis or a Map with an injected clock. Include owner in the key, invalidate after writes, test expiry and recover from cache failure.
- [ ] **20 min Coding drill** · Implement LRU capacity two. Put A, put B, get A, put C. Demonstrate which entry is evicted and why.

**Completion check** · Show miss, hit, refresh after rename and database fallback. B must be evicted. Explain what the Map version cannot guarantee across instances.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · REST mutations

- [ ] Connect create, rename and delete to the API. Disable duplicate submits and recover from a failed edit. **Explain aloud** · When would you roll back an optimistic update?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 12

### Login, sessions and API security

Mon, 11 Jan 2027 · Reference after practice · Projects 06, boards 03, 09, 10

- [ ] **15 min recall** · D11, D09, D05
- [ ] **120 min interview** · Use the six rounds below.

Password hashing and salts, Argon2, JWT verification, opaque refresh tokens, hashed session records, HttpOnly cookies, logout, RBAC, ownership, validation, rate limiting, CORS, XSS, CSRF and SQL injection.

1. **00–10 min**  Draw signup, credential verification and access token issuance.
2. **10–30 min**  What claims and account checks protect an authenticated endpoint?
3. **30–60 min**  Why store a hash of the refresh token? What remains usable after logout?
4. **60–80 min**  Two refresh calls arrive together. How do you ensure only one succeeds?
5. **80–105 min**  What should happen if the role lookup fails? Compare your implementation with a safer policy.
6. **105–120 min**  Explain a personal contribution to authentication, testing or hardening.

- [ ] **40 min primary task** · Model sessions with synthetic IDs. Write a conditional update that consumes one active refresh record and creates its successor in one transaction. Add owner and role checks to the API using a test identity.
- [ ] **20 min SQL drill** · Using the fixture, find duplicate non-null emails ignoring case and whitespace. Explain how a unique constraint changes concurrent signup behavior.

**Completion check** · One refresh wins, a repeated token fails and an unauthorized role cannot update data. The duplicate email has two records. Explain how 401 differs from 403.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · React Router

- [ ] Add list, detail and login routes. Redirect anonymous users and handle an expired session. **Explain aloud** · Why must the backend enforce authorization too?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 13

### Google OAuth and account linking

Tue, 12 Jan 2027 · Reference after practice · Projects 07, board 02

- [ ] **15 min recall** · D12, D10, D06
- [ ] **120 min interview** · Use the six rounds below.

OAuth 2.0, OpenID Connect, authorization code, redirect URI, scopes, consent, signed flow cookie, state, nonce, PKCE, JWKS, claims, provider subject, account linking and application sessions.

1. **00–10 min**  Which problem does OIDC solve on top of OAuth?
2. **10–30 min**  Trace browser redirects, backend callback and code exchange. Which values stay server-side?
3. **30–60 min**  How do state, nonce and the PKCE verifier protect different parts of the flow?
4. **60–80 min**  What happens on an expired flow cookie, mismatched audience or reused callback?
5. **80–105 min**  An existing local user shares an email with a Google identity. How should linking work?
6. **105–120 min**  Describe which checks your application performs and which a library performs.

- [ ] **40 min primary task** · Draw browser, auth API, provider and user store. Implement a decision function over prevalidated fake claims and flow state. Cover login, authenticated linking, conflict and expired state. Do not use real tokens.
- [ ] **20 min Coding drill** · Index identities by issuer and subject. Test two issuers with the same subject and a changed email.

**Completion check** · Mismatched state stops the flow. Matching email alone never links an account. Distinguish an ID token, provider access token and your own session.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Context API

- [ ] Create an auth context with user, status and sign-out action. Keep the credential exchange on the server. **Explain aloud** · When does a provider value cause unnecessary renders?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 14

### GraphQL and AppSync

Wed, 13 Jan 2027 · Reference after practice · GraphQL 02–12, boards 15 and 21

- [ ] **15 min recall** · D13, D11, D07
- [ ] **120 min interview** · Use the six rounds below.

Schema, scalar and input types, variables, nullability, query, mutation, subscription, resolver parent/args/context/info, DataLoader, pagination, authorization, selection sets and query complexity.

1. **00–10 min**  When would you choose REST over GraphQL for a device list?
2. **10–30 min**  Design User, Device and Telemetry. Trace nested resolver execution.
3. **30–60 min**  How does a request-scoped DataLoader avoid cross-user leakage and N+1 queries?
4. **60–80 min**  An alert is stored but no subscription update appears. What fields and filters do you inspect?
5. **80–105 min**  Explain AppSync mutation results, NONE data source, signed publishing and reconnect recovery.
6. **105–120 min**  Describe your work on onEntityEvent. How did you test a permitted and a filtered event?

- [ ] **40 min primary task** · Write a schema, one variable-based query and an owner-scoped resolver. Mock a three-device telemetry loader. Trace a mutation result with a missing filter field and a corrected one.
- [ ] **20 min SQL drill** · Fetch the newest reading per device using one ranked query. Include an ID tie-breaker. Compare with three individual reads.

**Completion check** · Use one batched read for multiple IDs. Device 1 returns reading 102. Device 2 returns 103. Explain partial data and what a disconnected client must fetch later.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · GraphQL client

- [ ] Render a device query with variables, partial results and an errors array. Mock a reconnect and refresh the list. **Explain aloud** · Can an HTTP 200 contain GraphQL errors?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 15

### AWS Lambda and API Gateway

Thu, 14 Jan 2027 · Reference after practice · AWS 01–03, TS 14–16

- [ ] **15 min recall** · D14, D12, D08
- [ ] **120 min interview** · Use the six rounds below.

Handlers, event envelopes, authorizers, proxy responses, execution reuse, cold starts, initialization, memory and CPU, reserved vs provisioned concurrency, timeouts, throttling, aliases, sync vs async invocation.

1. **00–10 min**  Trace API Gateway through a Lambda to the store and back.
2. **10–30 min**  Why can a cold start affect p99? Compare reserved and provisioned concurrency.
3. **30–60 min**  What does reuse permit and which request fields must never persist?
4. **60–80 min**  A downstream request outlives the client timeout. What happens if the client retries?
5. **80–105 min**  Compare retry responsibility for HTTP, async invocation and a polled queue.
6. **105–120 min**  Describe one Lambda you worked on, its trigger, permissions and failure signal.

- [ ] **40 min primary task** · Rebuild POST /devices from a blank TypeScript file as a Lambda handler with an injected store. Choose a concrete authorizer shape. Validate null, malformed JSON, absent owner, duplicate ID and a successful request.
- [ ] **20 min Coding drill** · At 120 requests/s and 250 ms average duration, estimate mean concurrency. Repeat at 500 ms and explain headroom.

**Completion check** · Return a serialized response body. Test 401, 400, 409 and 201. Mean estimates are 30 and 60 concurrent requests. Explain why peaks may be higher.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Custom hooks

- [ ] Extract useDevices with loading, error, data and refresh. Keep abort cleanup and typed return values. **Explain aloud** · Which rules must every custom hook follow?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 16

### DynamoDB access patterns

Fri, 15 Jan 2027 · Reference after practice · AWS 04, boards 04 and 19

- [ ] **15 min recall** · D15, D13, D09
- [ ] **120 min interview** · Use the six rounds below.

Partition and sort keys, Query vs Scan, GSI and LSI, consistency, conditional writes, transactions, batch writes, capacity, TTL, pagination, Streams, hot partitions and write sharding.

1. **00–10 min**  List the reads needed before proposing keys for telemetry.
2. **10–30 min**  How would you find a device by certificate ID? What delay can a GSI introduce?
3. **30–60 min**  Can a high-cardinality key still be hot? Give a concrete traffic distribution.
4. **60–80 min**  A two-item batch partially succeeds. What should be retried?
5. **80–105 min**  Compare a conditional put with a multi-item transaction for duplicate prevention.
6. **105–120 min**  Which keys and indexes were in the actual project and which would you redesign?

- [ ] **40 min primary task** · Sketch a registry lookup, reverse lookup and time-ordered readings. Write example key values and a conditional create request. Simulate two writers and a partial batch response using a fake store.
- [ ] **20 min Coding drill** · Write a pagination loop over fake pages. Page 1 has no items and a continuation key. Page 2 has one reading and no key.

**Completion check** · The second create loses. Only unprocessed items retry. The paginator returns the second page. Explain why TTL does not guarantee immediate expiry.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · React rendering

- [ ] Add pagination and a load-more control. Merge by event ID and ignore duplicate pages. **Explain aloud** · What identity should each list item use?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 17

### AWS asynchronous messaging

Sat, 16 Jan 2027 · Reference after practice · AWS 05, Messaging 54–55

- [ ] **15 min recall** · D16, D14, D10
- [ ] **120 min interview** · Use the six rounds below.

SQS standard and FIFO, visibility timeout, retention, DLQ and redrive, partial batch responses, SNS fan-out, EventBridge rules, Lambda event-source mapping, retries, ordering and idempotency.

1. **00–10 min**  When should a producer call directly, enqueue work or publish an event?
2. **10–30 min**  Trace poll, visibility, processing and deletion in an SQS-triggered Lambda.
3. **30–60 min**  Why can a message be delivered again after a successful database commit?
4. **60–80 min**  In a standard-queue batch of five, two fail. What must the handler return and configure?
5. **80–105 min**  How would order-sensitive FIFO processing change your failure strategy?
6. **105–120 min**  Explain an alert backlog. What would queue age, DLQ counts and concurrency tell you?

- [ ] **40 min primary task** · Build a handler for five fake standard SQS records. Fail m2 and m4 once. Return batchItemFailures with message IDs. Model an enabled partial response and replay those failures.
- [ ] **20 min DSA drill** · Implement a sliding-window count of alerts within 60 seconds. Test seconds 0, 30, 60 with an open lower bound.

**Completion check** · First result names m2 and m4 only. After replay there are five distinct successful effects. Window counts are 1, 2, 2. Explain how a durable marker and business effect stay consistent.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Redux fundamentals

- [ ] Model alert filters and selected site in a Redux Toolkit slice. Trace action, reducer, store and selector. **Explain aloud** · What belongs in local state instead?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 18

### Kafka and stream processing

Sun, 17 Jan 2027 · Reference after practice · Messaging 55, boards 06–07

- [ ] **15 min recall** · D17, D15, D11
- [ ] **120 min interview** · Use the six rounds below.

Kafka partitions, offsets, consumer groups, keys, retention, lag, rebalancing, delivery semantics, Kinesis shards, checkpoints, partial batch handling, RabbitMQ acknowledgments and BullMQ jobs.

1. **00–10 min**  How does a retained log differ from a work queue?
2. **10–30 min**  Trace a device event through two consumer groups. Where is order guaranteed?
3. **30–60 min**  What happens when consumers exceed the number of partitions?
4. **60–80 min**  A worker commits a database write then crashes before advancing its offset. What repeats?
5. **80–105 min**  Choose Kafka, Kinesis, RabbitMQ, SQS or BullMQ for replay, routing and local background jobs.
6. **105–120 min**  Which broker did you operate directly? Explain unfamiliar choices as a design comparison.

- [ ] **40 min primary task** · Simulate a partition with offsets 20, 21 and 22. Fail 21 after 20 succeeds. Save the next safe offset. Replay with an event-ID guard. Compare stream checkpoints with SQS message IDs.
- [ ] **20 min Coding drill** · Merge two timestamp-sorted device feeds in linear time. Define a stable rule for equal times and test an empty feed.

**Completion check** · Checkpoint 21 while it is unresolved. After safe replay advance to 23. Demonstrate no duplicate effect and explain the cost of per-key ordering.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Redux async work

- [ ] Add a thunk for loading alerts, with pending, fulfilled and rejected states. Ignore a stale request ID. **Explain aloud** · Compare Context, Redux and a server-data cache.

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 19

### AWS infrastructure and security

Mon, 18 Jan 2027 · Reference after practice · AWS 01, 03–04 and 06–07

- [ ] **15 min recall** · D18, D16, D12
- [ ] **120 min interview** · Use the six rounds below.

Regions, availability zones, VPCs, public and private subnets, security groups, NAT and endpoints, EC2 vs ECS vs Lambda, RDS, Aurora, RDS Proxy, S3, EBS, EFS, IAM, STS, KMS, Secrets Manager and SSM.

1. **00–10 min**  Choose compute for a short HTTP request and for a long-running worker.
2. **10–30 min**  Trace a private Lambda reaching RDS, S3 and an external provider. What routes does each need?
3. **30–60 min**  How do roles, trust policies and resource permissions work together?
4. **60–80 min**  A function reads one parameter in dev but gets AccessDenied in test. What do you compare?
5. **80–105 min**  Design a private S3 upload and an archive for activity logs older than 90 days.
6. **105–120 min**  Defend a storage choice, backup policy, restoration test and least-privilege rule.

- [ ] **40 min primary task** · Draw network and trust boundaries. Draft scoped permissions for one SSM parameter, one secret and a single S3 prefix. Review the cases of a different environment or encrypted parameter. Use placeholders.
- [ ] **20 min SQL drill** · Select rows older than a fixed cutoff in a mock activity_log. Specify archive verification, restore test and a bounded deletion plan without deleting anything.

**Completion check** · Identify the exact caller and resource, distinguish GetParameter from GetParameters, and explain when decryption rights apply. Compare proxy pooling and read replicas.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · File uploads

- [ ] Mock a private S3 presigned upload. Validate size and type, show progress and handle expiry. **Explain aloud** · Which upload checks must also run server-side?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 20

### Git and GitHub Actions

Tue, 19 Jan 2027 · Reference after practice · Node bank 08, AWS 07

- [ ] **15 min recall** · D19, D17, D13
- [ ] **120 min interview** · Use the six rounds below.

Working tree, index, HEAD, branches, fetch vs pull, merge vs rebase, conflicts, stash, cherry-pick, revert vs reset, reflog, pull requests, CI/CD, npm ci, ESLint, secrets, OIDC and environment approvals.

1. **00–10 min**  What happens during add, commit and push?
2. **10–30 min**  When is rebasing safe? Show how the commit graph changes.
3. **30–60 min**  A shared release introduced a regression. How would you revert it safely?
4. **60–80 min**  How could tests pass locally and fail in CI? Inspect runtime and lockfile differences.
5. **80–105 min**  Design a PR pipeline with quality checks, a release artifact and short-lived deployment credentials.
6. **105–120 min**  Explain a test or stage deployment you coordinated and how you handled a dependency.

- [ ] **40 min primary task** · In a disposable local repository, branch twice, edit the same line, resolve a conflict and revert one ordinary commit. Draft a GitHub Actions workflow for checkout, install, lint, type-check and Jest.
- [ ] **20 min DSA drill** · Detect a dependency cycle in A requires B, B requires C, C requires A. Explain visited vs active path.

**Completion check** · Save git log --graph and the restored content. The workflow must block a failing test. Identify the three-node cycle and test an acyclic chain too.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Frontend quality

- [ ] Add lint, type-check, test and build scripts to the UI. Reproduce one failed check and fix it. **Explain aloud** · How do you stop a broken UI release?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 21

### Docker and infrastructure as code

Wed, 20 Jan 2027 · Reference after practice · AWS 07, Node bank 08

- [ ] **15 min recall** · D20, D18, D14
- [ ] **120 min interview** · Use the six rounds below.

Images, containers, layers, multi-stage Dockerfiles, .dockerignore, Compose, networks, volumes, health checks, non-root users, ECS tasks, CDK constructs and stacks, CloudFormation, SAM and Serverless Framework.

1. **00–10 min**  Distinguish an image, a running container and a persisted volume.
2. **10–30 min**  Why copy lockfiles before source code? Compare build-time and runtime configuration.
3. **30–60 min**  Why does localhost fail between an API container and a database container?
4. **60–80 min**  Your service starts before the database is ready. What should readiness and retries do?
5. **80–105 min**  Compare CDK synth and diff, SAM local invocation and Serverless Framework packaging.
6. **105–120 min**  Describe a release or runtime upgrade. What did you verify before promoting it?

- [ ] **40 min primary task** · Containerize the Day 6 API. Draft a Compose file for the API and PostgreSQL with a named volume. Set a non-root user. Sketch the same service as a Lambda, role and API in CDK or SAM.
- [ ] **20 min Coding drill** · Write a configuration parser that rejects a missing database URL, an empty port and a port outside 1–65535. Never print the secret.

**Completion check** · Check /health and service-name resolution if Docker is available. Otherwise review the build stages and mark runtime verification pending. Explain rollback and secret handling.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Frontend build

- [ ] Create a production React build and inspect bundle output. Separate public configuration from backend secrets. **Explain aloud** · What can a user inspect in a browser bundle?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 22

### AWS IoT Core and MQTT

Thu, 21 Jan 2027 · Reference after practice · AWS 08, boards 19–20

- [ ] **15 min recall** · D21, D19, D15
- [ ] **120 min interview** · Use the six rounds below.

Broker, publish and subscribe, client ID, topic filters, QoS 0 and 1, reconnects, retained messages, persistent sessions, Last Will, device shadows, desired/reported/delta, IoT Rules, telemetry and command correlation.

1. **00–10 min**  Trace a temperature reading from the device to storage.
2. **10–30 min**  Compare publish, receive and subscribe permissions. Where do topic wildcards belong?
3. **30–60 min**  How would a shadow reconcile a desired pump setting after an offline period?
4. **60–80 min**  Two QoS 1 messages arrive twice and out of order. How do you protect current state?
5. **80–105 min**  How do you correlate a command with a reply and handle a late acknowledgment?
6. **105–120 min**  Explain an integration issue you investigated with a firmware engineer.

- [ ] **40 min primary task** · Model an in-memory shadow for pump speed. Start reported at 800, desired at 1000, simulate reconnect and update reported. Add a command ID and process an old reply after the latest one.
- [ ] **20 min DSA drill** · Use BFS on a gateway with two children and a shared downstream sensor. Visit the sensor once and handle a cycle.

**Completion check** · Delta disappears after agreement. A stale acknowledgment cannot complete the current command. Draw the telemetry topic and distinguish state from history.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Live state

- [ ] Display desired and reported pump speeds with pending, confirmed and offline states. **Explain aloud** · Why can the UI show a different value from the device?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 23

### Device registration and provisioning

Fri, 22 Jan 2027 · Reference after practice · Projects 03, boards 04 and 11

- [ ] **15 min recall** · D22, D20, D16
- [ ] **120 min interview** · Use the six rounds below.

/register, /getcertificate, API Gateway, Joi validation, SSM, environment routing, reverse lookup, uniqueness, CSR, private key, proof of possession, AWS Private CA, IoT policy, Thing and EXCLUSIVE_THING.

1. **00–10 min**  Why separate manufacturing registration from certificate issuance?
2. **10–30 min**  Walk through the identifiers, validation order and two registry items.
3. **30–60 min**  What does the device send in a CSR? Which key stays local?
4. **60–80 min**  How could two registrations pass a read-before-write check? What happens on partial failure?
5. **80–105 min**  Explain exclusive principal attachment, CA selection and a cross-account role if used.
6. **105–120 min**  Which checks did you implement? Which belong to the factory, firmware or cloud team?

- [ ] **40 min primary task** · Draw the two request flows side by side. Write a mock registration service with two unique keys and a certificate request validator. Test invalid type, duplicate serial, missing CSR and valid registration.
- [ ] **20 min SQL drill** · Design uniqueness constraints for serial and internal ID. Test a duplicate insert in the local practice database. Roll back the test.

**Completion check** · Explain why a CSR contains more than a public key. EXCLUSIVE_THING limits that principal to one Thing. It does not limit the Thing to one certificate. Separate actual batch behavior from proposed atomicity.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Onboarding UI

- [ ] Build a two-step registration form with field errors and a retry-safe confirmation screen. Use fake IDs only. **Explain aloud** · How do you stop duplicated form submissions?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 24

### Device certificate rotation

Sat, 23 Jan 2027 · Reference after practice · Projects 04, boards 05, 12 and 13

- [ ] **15 min recall** · D23, D21, D17
- [ ] **120 min interview** · Use the six rounds below.

Device Defender audit, SNS task ID, findings, eligibility, IoT Jobs, create, CSR, Private CA, statusDetails, backup, restart, commit, terminal cleanup, DynamoDB state, Core and Gen2.

1. **00–10 min**  Why rotate early and keep the old certificate available?
2. **10–30 min**  Trace the audit task ID to a device-specific job. Distinguish job status from rotation progress.
3. **30–60 min**  Which checks prove that a Core device is using the new certificate?
4. **60–80 min**  What if the device reboots, reconnect fails, or the commit response is lost?
5. **80–105 min**  Compare Core proof with Gen2 equipment behind a parent. Who owns the cloud connection?
6. **105–120 min**  Explain one permission, targeting or state issue you personally diagnosed. How did you verify the fix?

- [ ] **40 min primary task** · Draw old-only, both and new-only states. Implement a pure decision function for verified success, explicit pre-commit failure, ambiguous timeout and duplicate completion. Record which identity is safe to retire.
- [ ] **20 min Coding drill** · Feed START, CREATE, COMMIT, SUCCESS, SUCCESS to a state machine. Reject COMMIT before CREATE. Count cleanup requests.

**Completion check** · Retire the old identity only after verified success. Preserve both for an ambiguous post-commit timeout pending reconciliation. Prove duplicate completion cannot repeat cleanup. Confirm real settings from your notes.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Progress UI

- [ ] Show rotation states, an unresolved timeout and a safe retry message. Avoid displaying credentials. **Explain aloud** · Why should timeout differ from a confirmed failure?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 25

### Device synchronization and profiles

Sun, 24 Jan 2027 · Reference after practice · Boards 17–24, Projects 09

- [ ] **15 min recall** · D24, D22, D18
- [ ] **120 min interview** · Use the six rounds below.

FullSync, DocSync, system/equipment/space records, versions, SQL projection, DynamoDB current state and telemetry, AppSync completion, device profiles, pumps, valves, lights, thermostats, SWC and water quality.

1. **00–10 min**  Explain snapshot vs incremental synchronization and when each is needed.
2. **10–30 min**  Trace a full snapshot from receipt through persistence to the completion event.
3. **30–60 min**  Which version and entity checks protect against a late patch?
4. **60–80 min**  What if a partial write succeeds but publishing completion fails?
5. **80–105 min**  How do generic and water-feature profiles resolve pumps, valves, presets and missing telemetry?
6. **105–120 min**  Walk through one equipment mapping you implemented and one fallback you verified.

- [ ] **40 min primary task** · Build a reducer for snapshot v5, patch v6, duplicate v6 and stale v4. Map a pump and a thermostat into a UI response. State how a missing sensor differs from an actual zero value.
- [ ] **20 min SQL drill** · Return each device and its latest reading, including device 3 with no readings. Use ROW_NUMBER and a left join with the rank condition in ON.

**Completion check** · Final state stays at v6. Expect 102, 103 and NULL. Explain the completion boundary. Rehearse model fallback, salt, pH, boost status and heater source priority using one real example.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Device details

- [ ] Render a device detail page with missing, stale and zero readings. Convert display units only at a defined boundary. **Explain aloud** · How would you test a stale update?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 26

### Alerts, AppSync and mobile push

Mon, 25 Jan 2027 · Reference after practice · Projects 05, boards 06 and 14–16

- [ ] **15 min recall** · D25, D23, D19
- [ ] **120 min interview** · Use the six rounds below.

IoT Rule, Kinesis, Lambda, normalization, DynamoDB conditional put, AppSync live delivery, A001 and GEN001, RDS enrichment, preferences, local time, buffering, SQS, SNS, APNs and FCM.

1. **00–10 min**  Trace one alert from MQTT to an online user and a background phone.
2. **10–30 min**  Where is the event deduplicated? What if persistence succeeds but publishing fails?
3. **30–60 min**  Compare A001 and GEN001 eligibility and the later delivery worker’s preference rules.
4. **60–80 min**  SNS accepted the publish but the phone is silent. What evidence do you check?
5. **80–105 min**  One recipient fails out of three. How do you avoid duplicate sends to the others?
6. **105–120 min**  Which AppSync or push change did you deliver? What belonged to another team?

- [ ] **40 min primary task** · Draw separate live and push branches after storage. Implement a mock routing table from your notes. Use one eligible A001, one buffered GEN001, one excluded equipment type and one duplicate.
- [ ] **20 min Coding drill** · Use allSettled on three sends with the middle one failing. Return failed recipient IDs only. Replay using an event-and-recipient key.

**Completion check** · Show the deduplication key and one retry target. Explain live connection limits, stale endpoints and a recovery path for a saved alert that missed notification.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Live notifications

- [ ] Use mock subscription events. Deduplicate by alert ID, unsubscribe on unmount and refresh missed data on reconnect. **Explain aloud** · How does an in-app event differ from mobile push?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 27

### Stripe payments and the outbox

Tue, 26 Jan 2027 · Reference after practice · Projects 08, boards 01, 07 and 08

- [ ] **15 min recall** · D26, D24, D20
- [ ] **120 min interview** · Use the six rounds below.

Stock reservation, Checkout, idempotency keys, signed webhook and raw body, session/amount/currency validation, unique event tracking, guarded order updates, outbox, Redis, BullMQ, retry, expiry sweeper and reconciliation.

1. **00–10 min**  Why is the browser success page insufficient evidence of payment?
2. **10–30 min**  Trace order creation, payment session reuse and signed webhook processing.
3. **30–60 min**  Distinguish a retried checkout request, repeated event ID and two events for one order.
4. **60–80 min**  The payment commits but email delivery fails. What rolls back and what retries?
5. **80–105 min**  A sweeper releases stock while a late payment arrives. What state transition must be protected?
6. **105–120 min**  Explain the actual transaction you worked on. Which side effects run after commit?

- [ ] **40 min primary task** · Use a local transaction or deterministic fake. Start order 13 as pending. Process one verified payment, repeat its event ID and submit a different ID for the same purchase. Simulate email failure after commit.
- [ ] **20 min SQL drill** · Write a guarded order update with RETURNING and an outbox insert in the same transaction. Repeat the transition. Roll back the exercise.

**Completion check** · Exactly one paid transition and one logical confirmation event. Email failure leaves the order paid. Explain the crash window after enqueue and before marking the outbox row published.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Checkout UI

- [ ] Mock a hosted checkout redirect. On return fetch the order status. Render pending, paid, failed and retry states. **Explain aloud** · Why must the server determine the amount?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 28

### Production reliability and incident response

Wed, 27 Jan 2027 · Reference after practice · AWS 07, Projects 10–11

- [ ] **15 min recall** · D27, D25, D21
- [ ] **120 min interview** · Use the six rounds below.

CloudWatch Logs, metrics, alarms, X-Ray, structured logging, request and correlation IDs, p95/p99, SLI/SLO, traces, PII masking, Node.js 22 upgrade, dependency remediation, release checks and rollback.

1. **00–10 min**  A customer reports a slow API. What are your first three checks?
2. **10–30 min**  Trace one request across API Gateway, Lambda and RDS. Which IDs survive a queue hop?
3. **30–60 min**  Latency rises while CPU stays normal. Compare pool wait, downstream latency and cold starts.
4. **60–80 min**  A dependency upgrade breaks one environment. How do you isolate, roll back and verify?
5. **80–105 min**  What alarms would catch an increasing backlog or missing alert deliveries?
6. **105–120 min**  Give a real STAR story covering QA, firmware or product coordination. State your personal action.

- [ ] **40 min primary task** · Use synthetic timings in ms. Before release the total is 100, query 40 and pool wait 5. After release total is 700, query 42 and pool wait 600. Write a timeline, competing hypotheses, mitigation and verification plan.
- [ ] **20 min Coding drill** · Compute nearest-rank p95 for 1 through 19 plus 900. Count 5xx responses by route using a Map. Redact credentials from a sample log.

**Completion check** · p95 is 19 and max is 900. Pool wait explains most of the sample change. Name the metric that would falsify your hypothesis. Include a regression test and rollback signal.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Frontend debugging

- [ ] Use network timing, console and React Profiler to separate API wait from rendering. Add an error boundary and a component test. **Explain aloud** · What errors escape a React error boundary?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 29

### System design for IoT telemetry

Thu, 28 Jan 2027 · Reference after practice · AWS 09, boards 06 and 17–21

- [ ] **15 min recall** · D28, D26, D22
- [ ] **120 min interview** · Use the six rounds below.

Requirements, throughput, storage, latency, load balancing, partitioning, replication, eventual consistency, ordering, backpressure, retention, replay, multi-zone failure, RPO and RTO.

1. **00–10 min**  Clarify device count, event rate, freshness and retention before drawing.
2. **10–30 min**  Estimate ingestion and raw storage for 100,000 devices sending 1 KB every 10 seconds.
3. **30–60 min**  Design the write path, current state, history, live updates and offline recovery.
4. **60–80 min**  One customer creates a hot partition while consumers lag. How do you protect other tenants?
5. **80–105 min**  Compare Kinesis and SQS. Where do you apply admission control, replay and deduplication?
6. **105–120 min**  Explain one cost trade-off and one observable signal for each major failure mode.

- [ ] **40 min primary task** · Draw a design in 20 minutes. Spend 10 minutes on keys and capacity and 10 on a regional interruption. Separate measured project facts from the hypothetical load. Include retention and a replay plan.
- [ ] **20 min DSA drill** · Maintain the largest three readings in a stream with a bounded min-heap. Use 5, 1, 9, 7, 2. Explain O(n log k) time and O(k) space.

**Completion check** · Expect 10,000 events/s and 864 GB/day using decimal units before overhead. Top values are 9, 7, 5. Explain what changes at ten times the rate.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Frontend system design

- [ ] Draw a real-time dashboard with paginated history, live state, list virtualization and reconnection. Add keyboard and screen-reader checks. **Explain aloud** · What would you measure before memoizing?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

---

## Day 30

### System design for orders and inventory

Fri, 29 Jan 2027 · Reference after practice · Projects 08–14, boards 01, 07 and 08

- [ ] **15 min recall** · D29, D27, D23
- [ ] **120 min interview** · Use the six rounds below.

Requirements, APIs, data model, uniqueness, reservation expiry, transactional outbox, eventual consistency, compensation, payment reconciliation, scaling, disaster recovery and ownership.

1. **00–10 min**  Give a 90-second overview of a checkout service and clarify its guarantees.
2. **10–30 min**  Design create order, checkout, payment status and cancellation contracts. Which values are trusted?
3. **30–60 min**  Two customers want the last unit. Draw locks, expiry and the transaction boundary.
4. **60–80 min**  A paid event arrives twice during an outage. How do you reconcile payment, inventory and email?
5. **80–105 min**  Defend a modular monolith vs services. What bottleneck would justify splitting it?
6. **105–120 min**  Tell a truthful ownership story, explain a disagreement and justify the next role you want.

- [ ] **40 min primary task** · From a blank page, draw the design and write pseudocode for reserve, pay and release. Walk through simultaneous buyers, provider timeout and consumer crash. Finish with a two-minute project pitch.
- [ ] **20 min SQL drill** · Run a reconciliation query for paid orders without a successful payment. Review the three lowest-scoring interview answers from the month after the drill.

**Completion check** · On a clean fixture only order 14 is missing payment evidence. Identify one owner for each state change. Pick three retests and book their next practice dates.

- [ ] **15 min debrief** · Save your score, the missed question, the correction and one piece of evidence. Repeat the question in 1, 3 and 7 days.

#### Optional frontend hour · Full-stack mock

- [ ] Demo list, login, detail, edit, error, live alert and checkout using mocks where needed. Spend the last 15 minutes explaining ownership honestly. **Explain aloud** · Which parts could you build unaided tomorrow?

[Calendar](#calendar) · [Prompt](#interview-prompt) · [SQL](#postgresql-data) · [Skill map](#skill-map)

## Skill map

F refers to the optional frontend hour. Each link opens the first day for that topic.

| Skill | Days | Coverage |
|---|---|---|
| JavaScript ES6+ | [01–02](#day-01) | Scope, copying, promises, scheduling, concurrency and retries |
| TypeScript | [03, 06, 15](#day-03) | Types, contracts, validation, generics and typed Lambda events |
| Node.js | [04–05, 28](#day-04) | Core APIs, workers, streams, modules, shutdown and Node 22 upgrade |
| Express and REST | [06, 12, 15](#day-06) | CRUD, validation, pagination, middleware, errors and rate limiting |
| Jest and testing | [07, 12, 27](#day-07) | Unit, integration, contract tests, async mocks and regression cases |
| PostgreSQL and MySQL | [08–09, 27, 30](#day-08) | SQL, constraints, locks, EXPLAIN, pool limits and recovery |
| Prisma and Sequelize | [09](#day-09) | Repository mapping, migrations, N+1 and transactions |
| MongoDB and Redis | [10–11](#day-10) | Documents, aggregation, indexing, caching and shared counters |
| Login and RBAC | [12](#day-12) | Hashing, JWT, session rotation, logout and ownership |
| Google OAuth 2.0 | [13](#day-13) | OIDC, state, nonce, PKCE, token verification and linking |
| GraphQL and AppSync | [14, 25–26](#day-14) | Schema, DataLoader, subscriptions, filters and onEntityEvent |
| Lambda and API Gateway | [15, 17](#day-15) | Invocation, authorizers, concurrency, retries and throttling |
| DynamoDB | [16, 23–26](#day-16) | Indexes, access patterns, hot keys and conditional writes |
| SQS, SNS and EventBridge | [17, 26](#day-17) | Partial batches, fan-out, replay and dead-letter handling |
| Kafka and Kinesis | [18, 26](#day-18) | Ordering, offsets, partitioning, checkpointing and replay |
| AWS compute and storage | [19, 21](#day-19) | EC2, ECS, S3, EBS, EFS, RDS, Aurora, proxy and VPC |
| IAM and secrets | [19–20, 23](#day-19) | IAM, STS, KMS, Secrets Manager, SSM parameters and OIDC |
| Git and CI/CD | [20–21, 28](#day-20) | GitHub Actions, branching, release PRs, ESLint and rollback |
| Docker and IaC | [21](#day-21) | Compose, CDK, CloudFormation, AWS SAM and Serverless Framework |
| AWS IoT Core | [22–23](#day-22) | MQTT, shadows, IoT Rules, X.509, mTLS and EXCLUSIVE_THING |
| Certificate rotation | [24](#day-24) | Device Defender, SNS, IoT Jobs, Core, Gen2 and cleanup |
| Sync and equipment | [25](#day-25) | FullSync, DocSync, profiles, telemetry, commands and UI state |
| Push notifications | [26](#day-26) | GEN001, A001, eligibility, delivery, failure and recovery |
| Stripe and background jobs | [27, 30](#day-27) | Checkout, signed webhooks, idempotency, outbox and BullMQ |
| Observability | [28–30](#day-28) | CloudWatch, X-Ray, safe logs, incident response and remediation |
| System design | [29–30](#day-29) | Capacity, partitions, recovery, consistency and compensation |
| Team and ownership | [06–07, 20, 28–30](#day-06) | QA, firmware, web, mobile, mentoring, delivery and STAR stories |
| Frontend fundamentals | [F01–05](#day-01) | HTML5, CSS3, responsive design, Tailwind CSS and browser events |
| React and TypeScript | [F06–16](#day-06) | Hooks, Router, forms, Context, REST and GraphQL integration |
| Redux and UI quality | [F17–30](#day-17) | State, effects, testing, performance, accessibility and demo |

## Checkpoints

**Day 07** · Run the CRUD test suite. Re-answer your weakest JavaScript question and explain the first bug you caught.

**Day 14** · Demonstrate an owner-protected read and a SQL query. Trace an account-link conflict and a GraphQL failure.

**Day 21** · Show the AWS request path, retry evidence and deployment checks. Name one task that still needs a real environment.

**Day 28** · Explain registration, rotation, sync, push and payment in 90 seconds each. Use a different failure for each flow.

**Day 30** · Revisit the three weakest answers. Complete reviews due after the calendar ends through 5 February. Keep practising areas with missing evidence.

## Reference key

**JS** · JavaScript Interview, 200 Questions and Answers. Q061–070 and Q151–160 are timed coding sets. Try Q191–200 for harder implementations.

**Node** · Node.js revision workbook, Days 31–40, and the Node.js interview question bank. Numbers after “bank” refer to sections.

**TS and GraphQL** · TypeScript workbook, Days 58–59, and GraphQL workbook, Days 56–57. The numbers on the cards refer to sections within the relevant workbook.

**DB, Data and Messaging** · Database workbook, Days 41–48. Backend data workbook, Days 49–54. Messaging workbook, Days 54–55. These references use the original study day.

**AWS and frontend** · AWS Backend Interview Questions and Answers, sections 1–10. For the optional hour, use Frontend Interview Questions and Answers for Four Years, sections 1–12.

**Projects and boards** · Master Project Revision Guide, sections 3–14. Use the numbered Interview Whiteboard Diagrams. Redraw from memory first, then compare.

## Before an interview

Use the five résumé versions as a skills inventory. Before an HR round, reconcile the employer, client, title and dates against your records. Separate individual work, team decisions and improvements you would propose. Give one example of mentoring, one production incident and one cross-team release. Never invent a metric.
