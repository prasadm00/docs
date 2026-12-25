# Brillio | AWS Lambda Developer interview plan

Prasad Makam · Node.js and TypeScript · 25–27 December 2026 · IST · 20 focused hours

## 1. Topics by round

Three rounds are confirmed. The format is unverified. Plan for two technical rounds and a managerial or HR discussion. Have code ready from the first call.

### Round 1 · Technical screen — Highest priority

- **JavaScript & Node.js**  
  Event loop, microtasks, timers, libuv, blocking work, promises, closures, hoisting, this, object copies and async errors. Predict output, then implement a short function. [1, 2, 3, 4]

- **Live coding & SQL**  
  Flatten an array, join records by ID, combine concurrent API results and explain complexity. Practise joins, grouping, latest rows and salary ranking. [1, 2, 6]

- **AWS & your role**  
  Introduce your work in 60 seconds. Trace device registration through API Gateway, Lambda and storage. Cover cold starts, request validation, JWT and owner checks.

### Round 2 · Practical backend and design — Prepare for follow-ups

- **Build & test**  
  Write a TypeScript CRUD handler, choose DynamoDB keys, mock a dependency in Jest, test failure cases and explain when RDS is a better fit. Be ready to write only one route.

- **Failure scenarios**  
  Handle a duplicate SQS event, one bad record in a batch, a slow database and a failed S3 import. Compare SNS fan-out with EventBridge routing. Justify retries and recovery.

- **Operations**  
  Diagnose a timeout after a deployment. Explain CloudWatch evidence, concurrency, memory tuning, secrets, CI/CD and rollback. Use a real incident you can defend.

### Round 3 · Managerial, client or HR — Keep a technical example ready

- **Ownership**  
  What did you personally implement? How did you resolve a cross-team issue? Explain an engineering trade-off to a client and describe a release decision you would change.

- **Fit & logistics**  
  Why Brillio, why change now, notice period, availability, work location and expected compensation. If this is a technical panel, return to your alert pipeline and discuss scale.

### Candidate reports

These are individual accounts from adjacent roles. Some overlap your notes. The practice questions and round assignments are my recommendations for your JD, not an official Brillio sequence.

1. [MERN, India · Jul 2026 (Jointaro)](https://www.jointaro.com/interviews/companies/brillio/experiences/mern-stack-engineer-india-july-7-2026-no-offer-positive-c7989aff/) — Concurrent API calls and promise handling

2. [Full stack · Jul 2024 (Jointaro)](https://www.jointaro.com/interviews/companies/brillio/experiences/full-stack-engineer-hyderabad-telangana-july-1-2024-no-offer-neutral-1eee1721/) — AWS, JWT, array flattening and joining objects

3. [Senior engineer · Jul 2021 (Jointaro)](https://www.jointaro.com/interviews/companies/brillio/experiences/senior-software-engineer-bengaluru-karnataka-july-1-2021-accepted-offer-positive-a951aeec/) — Two technical rounds, HR and the event loop

4. [Full stack · Jan 2025 (Medium)](https://medium.com/@rlogeshfive/my-interview-experience-at-brillio-technology-full-stack-developer-4-years-d0d987b90aa8) — Logesh Ravi on JS output, closures and tests

5. [Senior engineer · Nov 2026 (Jointaro)](https://www.jointaro.com/interviews/companies/brillio/experiences/senior-software-engineer-pune-maharashtra-november-14-2026-accepted-offer-positive-9408d80b/) — Pune report of Coderbyte before L1 and L2

6. [Senior engineer · Jun 2021 (Jointaro)](https://www.jointaro.com/interviews/companies/brillio/experiences/senior-engineer-india-june-1-2021-accepted-offer-positive-05932fc8/) — SQL salary ranking in a different stack

## 2. Friday, 25 Dec 2026 | Start with the first technical round

Four focused hours. Prepare as if a coding exercise comes first. Use JavaScript for timed problems and TypeScript for the Lambda exercise.

Breaks at 17:15-17:30 and 19:15-19:30.

- [ ] **16:00–16:30 · Record an introduction and a project walkthrough**  
  Give a 60-second introduction, then explain device registration in 90 seconds. Name your contribution, one failure and how you verified the fix. Spend the remaining time opening Node.js, your test runner and a SQL editor.

- [ ] **16:30–17:15 · Practise JavaScript output questions**  
  Predict three outputs before running the code in section 5 (coding practice). Explain closure scope, hoisting, this, shallow copies, promise chaining, timers and microtasks. For each error, write down the rule you missed.

- [ ] **17:30–18:15 · Explain how Node handles requests**  
  Draw the main thread, OS network I/O and libuv worker pool. Explain how CPU-heavy work affects other requests. Compare map with async forEach, Promise.all with allSettled, and sequential with bounded concurrent calls.

- [ ] **18:15–19:15 · Complete three timed problems**  
  Use J1-J3 in section 5 (coding practice). Spend 15 minutes flattening an array, 20 joining objects and 25 combining API results. Work without autocomplete. Before coding, state the input, output and one edge case.

- [ ] **19:30–20:05 · Rebuild retry logic and a closure**  
  Solve J4 in 25 minutes. Test first-call success, zero retries and permanent failure. Use the final 10 minutes for J5. Explain why the caller must observe the rejection.

- [ ] **20:05–20:30 · Simulate a short screening test**  
  Allow five minutes for two output predictions, 10 to solve J6 and 10 to explain your solution and correct mistakes. Record the two prompts you will repeat tomorrow.

**Checkpoint**  
By tonight, explain the event loop in three sentences and finish at least two of J1-J3 from a blank file.

## 3. Saturday, 26 Dec 2026 | Build a Lambda API and practise SQL

Eight focused hours. Use one device API for design, coding and testing. Local mocks keep setup short. Spend the saved time explaining trade-offs aloud.

Breaks at 10:30-10:45, 12:30-13:30 (lunch), 15:30-16:00 and 17:15-17:30.

- [ ] **09:00–09:30 · Recall before reading**  
  Redo the two Friday misses. Give the event-loop explanation and one reason for limiting concurrency. Use the remaining time to sketch a device registration request.

- [ ] **09:30–10:30 · Explain Lambda under load**  
  Trace event, context, initialization, handler and response. Compare cold and warm starts, client reuse, reserved vs provisioned concurrency and throttles. Explain timeout, memory, CPU and cost choices. Who retries for API Gateway, SNS and SQS?

- [ ] **10:45–11:45 · Design REST and secure the API**  
  Explain statelessness, verbs, idempotency, response codes and pagination. Compare REST proxy and HTTP API v2 events. Cover JWT claims, owner checks, 401 vs 403, IAM, CORS, rate limits and Express middleware.

- [ ] **11:45–12:30 · Choose the database**  
  Model a device lookup and an owner list. Explain partition and sort keys, GSI, Query vs Scan and consistency. Compare with joins and transactions in PostgreSQL. Sketch Lambda, VPC, security groups, RDS Proxy and a connection limit.

- [ ] **13:30–15:30 · Implement and test five routes**  
  Complete Lab A in section 5 (coding practice). Use 15 minutes for the contract, 60 for handlers, 30 for Jest tests and 15 for a walkthrough. Start with create and get. Protect owner checks and duplicate detection if you run short.

- [ ] **16:00–17:15 · Write SQL under a timer**  
  Use the sample data in section 6 (SQL practice). Allow 10 minutes for setup, 50 for Q1-Q6 and 15 to check edge cases. Explain WHERE vs HAVING and why a filter can remove rows from a LEFT JOIN.

- [ ] **17:30–18:15 · Defend two projects**  
  Spend 20 minutes on registration and certificate rotation, 15 on Stripe webhook processing and 10 on JWT refresh-token rotation. Use the follow-ups in section 7 (mock interviews). Identify one decision you owned in each project.

- [ ] **18:15–19:00 · Mock 1  /  Technical screen**  
  Use the 35-minute mock in section 7 (mock interviews). Spend the last 10 minutes correcting one explanation and one code or SQL error. Repeat them on Sunday.

**Checkpoint**  
Demonstrate a duplicate create and a cross-owner read. Explain your SQL results for tied salaries and devices with no alerts.

## 4. Sunday, 27 Dec 2026 | Protect the service when things fail

Eight focused hours. Work through one alert from ingestion to delivery. Test what happens when a dependency fails, then practise two interviews without notes.

Breaks at 10:30-10:45, 12:30-13:30 (lunch), 15:30-16:00 and 17:15-17:30.

- [ ] **09:00–09:30 · Recall and repeat**  
  Redo both misses from Mock 1. Then solve Q7 in section 6 (SQL practice) and explain a useful index. Give a one-sentence answer on DynamoDB vs PostgreSQL using two examples from your work.

- [ ] **09:30–10:30 · Design an alert pipeline**  
  Draw your actual SQS and AppSync flow. Compare SQS Standard and FIFO, SNS fan-out and EventBridge filtering. Write an event pattern for critical alerts. Explain retries, backoff, visibility timeout, dead-letter queue and replay.

- [ ] **10:45–11:45 · Code a duplicate-safe worker**  
  Use Lab B in section 5 (coding practice). Test a partial batch failure and a repeated business event. Explain atomic claims, stale in-progress records and a provider timeout after a successful send.

- [ ] **11:45–12:30 · Design a file import**  
  Sketch a presigned S3 upload and a CSV processor. Discuss permissions, object events, streaming, invalid records, duplicate files and progress tracking. Explain how you prevent the output from triggering the import again.

- [ ] **13:30–14:30 · Investigate a timeout after a release**  
  Use CloudWatch Logs Insights to trace one request. Compare versions, duration percentiles, errors, throttles, memory and DB connections. Consider a VPC or external API issue. Pick the next check, mitigation, rollback trigger and recovery metric.

- [ ] **14:30–15:30 · Rehearse a safe deployment**  
  Sketch a SAM or CDK stack and a GitHub Actions pipeline. Cover lint, tests, build, least-privilege IAM, Secrets Manager vs Parameter Store, staging, smoke tests, aliases, canary traffic and rollback. Explain your Node.js 22 upgrade.

- [ ] **16:00–17:15 · Mock 2  /  Practical backend**  
  Use the changed requirement, Q8 and the incident in section 7 (mock interviews). Spend 65 minutes on the mock and 10 on correcting your weakest step.

- [ ] **17:30–18:00 · Prepare ownership and HR answers**  
  Record three short examples covering an incident, a disagreement and a release. Confirm employment dates, notice period and compensation details. Prepare two questions for the panel.

- [ ] **18:00–18:45 · Mock 3  /  Managerial or client**  
  Use page 7. Explain a real decision, handle a scale change and answer HR questions. If the final panel is technical, use the alternate design prompt.

- [ ] **18:45–19:00 · Close the two biggest gaps**  
  Repeat one technical answer and one project story from memory. Set aside a single sheet with your opening, three decisions, two failure cases and two questions.

**Checkpoint**  
If you fall behind, skip extra reading, a live cloud setup and optional puzzles. Keep timed coding, SQL, the timeout drill and all three mocks.

## 5. Coding practice

Run each example separately. Predict the output before testing. For the loop, change var to let and explain the result.

~~~js
console.log('A'); setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C')); console.log('D');

const a = { address: { city: 'Pune' } }; const b = { ...a };
b.address.city = 'Goa'; console.log(a.address.city);

for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);
~~~

- [ ] **J1  /  15 min**  
  Flatten [1, [2, [], [3]], 4] without flat(). Preserve order. Test empty input. Explain stack depth.

- [ ] **J2  /  20 min**  
  Join users and devices by owner ID in O(users + devices) time. Keep users with no devices. Test one owner with two devices and a device whose owner is missing.

- [ ] **J3  /  25 min**  
  Write getDashboard(id). Fetch profile, devices and alerts concurrently. Profile is required. On an alerts failure, return the other results and a warning. Decide how to handle a device failure.

- [ ] **J4  /  25 min**  
  Write retry(fn, maxRetries, delayMs). Return the first success. Retry temporary failures only. No delay after the last attempt. Verify the number of calls and the final error.

- [ ] **J5  /  10 min**  
  Implement createCounter(start) using a closure. Show that two counters keep independent state. If time remains, write add(2)(3).

- [ ] **J6  /  10 min**  
  Count letters in “Brillio” ignoring case. Test the empty string and repeated letters. State your time and space complexity. Extra practice only if ahead: solve a two-pointer palindrome.

### Lab A · Device CRUD · 120 min

- [ ] **Routes**  
  Create and list at POST and GET /devices. Read, rename and delete at GET, PATCH and DELETE /devices/{id}. Use a verified owner ID, a client-supplied device ID and a name.

- [ ] **Design**  
  Model API Gateway HTTP API v2, a TypeScript handler and a mocked DynamoDB store. Query by owner, paginate and prevent duplicate creation and accidental upserts on PATCH.

- [ ] **Tests**  
  Check success, invalid JSON, missing identity, another owner’s ID, duplicate create, missing update, a second page and a store error. Log a request ID without logging tokens.

### Lab B · SQS partial failure · 60 min

- [ ] **Input**  
  Use a Standard queue. Messages m1, m2 and m3 carry event IDs A, B and A. A succeeds, B times out, then the duplicate A arrives. Process records independently.

- [ ] **Checks**  
  Show one completed effect for A and only m2 in batchItemFailures. Explain ReportBatchItemFailures, retry B and describe recovery if the provider sent B before the timeout. Test two workers racing on A.

## 6. SQL practice

Run this sample once in a fresh PostgreSQL session. Keep the same session for your queries. Use 2026-12-27 10:00:00 as the reference time. Include the lower bound and exclude the reference time.

~~~sql
CREATE TEMP TABLE employees(id int PRIMARY KEY, dept text, salary int);
INSERT INTO employees VALUES (1,'A',100),(2,'A',90),(3,'A',90),(4,'B',80),(5,'B',70);
CREATE TEMP TABLE users(id int PRIMARY KEY, name text);
INSERT INTO users VALUES (1,'Asha'),(2,'Dev'),(3,'Lin'),(4,'Jay');
CREATE TEMP TABLE devices(id int PRIMARY KEY, owner_id int REFERENCES users(id));
INSERT INTO devices VALUES (11,1),(12,1),(21,2),(41,4);
CREATE TEMP TABLE alerts(id int PRIMARY KEY, device_id int REFERENCES devices(id),
  event_id text, severity text, created_at timestamp);
INSERT INTO alerts VALUES
  (1,11,'a','critical','2026-12-26 12:00:00'),
  (2,11,'b','critical','2026-12-27 08:00:00'),
  (3,11,'b','critical','2026-12-27 08:00:00'),
  (4,12,'c','info','2026-12-27 09:00:00'),
  (5,21,'d','critical','2026-12-10 07:00:00'),
  (6,21,'e','info','2026-12-11 07:00:00');
~~~

- [ ] **Q1  /  Rank**  
  Find the second and third highest distinct salaries company-wide. Explain how ties affect the result.

- [ ] **Q2  /  Join**  
  Return each user’s name and number of devices. Include users with no devices.

- [ ] **Q3  /  Missing**  
  Which devices have never produced an alert? Write a second approach if time permits.

- [ ] **Q4  /  Group**  
  Find devices with at least two distinct critical events in the last 24 hours. Count a repeated event ID once per device.

- [ ] **Q5  /  Latest**  
  Return the latest alert for each reporting device. Break ties on created_at by taking the larger row ID.

- [ ] **Q6  /  Duplicates**  
  Return each repeated (device_id, event_id) pair with its row count. What constraint would prevent duplicates in a processed-events table?

- [ ] **Q7  /  Window**  
  Rank devices per owner by distinct event count. Keep ties at the same rank and include devices with zero events. Name an index for Q5 and explain how to inspect its query plan.

- [ ] **Q8  /  Mock 2**  
  Find owners who have at least one device but no alert on any device in the past seven days. Would a user with no devices be included?

### Check your results after each attempt

- **Q1-Q3**  
  Salaries 90 and 80. Device counts for Asha, Dev, Lin and Jay are 2, 1, 0 and 1. Device 41 has no alerts.

- **Q4-Q6**  
  Device 11 has two distinct critical events. Latest alert row IDs for devices 11, 12 and 21 are 3, 4 and 6. Pair (11, b) occurs twice.

- **Q7-Q8**  
  For Asha, device 11 ranks first and 12 second. Dev and Jay each have one device at rank one. The inactive owners with devices are Dev and Jay.

## 7. Mock interviews

Answer one question at a time. Finish before taking feedback. Use only real projects and verified outcomes.

### Project follow-ups

- **Registration**  
  Trace validation, identity and IoT policy attachment. What if registration succeeds halfway and the client retries? What did you implement?

- **Rotation**  
  Explain the Device Defender finding, SNS trigger, IoT Job and DynamoDB tracking. Which checks prevent duplicate jobs? Separate existing safeguards from proposed improvements.

- **Alerts**  
  Trace normalization, eligibility, SQS handoff and AppSync updates. What if one recipient fails? Distinguish your code from downstream delivery.

- **Payments**  
  Explain Stripe signature verification, event tracking and transactional state changes. What if two events concern one order? How do you handle a retry after a timeout?

- **Auth & releases**  
  Explain hashed refresh tokens, expiry, rotation and revocation. For the Node.js upgrade, describe one risk, the test you ran and your rollback plan.

### Mock 1 · Technical screen · 35 min + 10 min review

5 min for your introduction and registration flow. 10 min on the event loop and cold starts. 12 min to return the latest reading per device, breaking timestamp ties by sequence number. 8 min to find the highest-paid employees in each department, including ties.

- [ ] **Target**  
  Run the code on duplicates, keep SQL ties and give both explanations in under a minute each.

### Mock 2 · Practical backend · 65 min + 10 min review

35 min to add a version-checked device rename. Reject stale updates atomically and test success and conflict. 10 min for Q8. 20 min on a Lambda timeout after deployment. Explain what you check first, what evidence would change your mind and when you would revert.

- [ ] **Target**  
  Show two passing tests, correct owner IDs and one concrete signal that confirms recovery.

### Mock 3 · Managerial or client · 45 min

15 min on an escalation and your decision. 15 min to explain a tenfold traffic spike to a client. If technical, redesign the S3 import for duplicate files and partial failures. 10 min for motivation, availability and pay. 5 min for your questions on ownership and first-quarter goals.

- [ ] **Target**  
  Name your decision, trade-off and verified result. Give one specific reason this role fits your experience.
