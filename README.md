# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions

* ...



------------------- 

# Job Workers: Complete Interview Question Bank

*Camunda 8 interview prep, senior/lead level. Built topic by topic from the official "Job workers" page (docs v8.10), so every section of the page is covered.*

**Legend:** ⭐ = top-30 focus question. 🪝 = memory hook (keyword chain to rebuild the answer).

**Topic map (tick off as you revise):**
1. What a job worker and a job are
2. Job properties (type, custom headers, key, variables, tags)
3. Requesting jobs (polling, activation parameters)
4. Long polling
5. Job queuing and decoupling
6. Completing and failing jobs (retries, backoff, incidents, variable scoping)
7. Job result (corrections and denial)
8. Timeouts, at-least-once delivery, idempotency, timeout update
9. Job streaming (how it works, polling vs streaming, backpressure, proxying, troubleshooting)
10. Job prioritization
11. Tags
12. Job leasing
13. Scenario and design questions that cut across topics

---

## ⭐ Focus List: Top 30 Questions (study these first)

**How to use the hooks (🪝):** a hook is a short chain of keywords, not a sentence. Read the question, say the hook, then expand it into a 30-60 second spoken answer. If you can rebuild the full answer from the hook, you know it. In the notebook, write only the hooks.

| # | Question (short) | Memory hook |
|---|---|---|
| 4 | Lifecycle of a service task | Reach → create job → pause → worker activates → work → complete/fail → continue |
| 9 | Is the job type case-sensitive? | Type = exact match. Case and spelling are the #1 "jobs sit idle" cause |
| 13 | Headers vs variables | Headers = HOW (static). Variables = WHAT (runtime) |
| 16 | Why set `fetchVariables`? | Fetch only what you need |
| 19 | Request parameters | W-T-M-F: Worker, Timeout, MaxJobsToActivate, FetchVariables |
| 21 | Many workers on one type | Scale out. One job, one worker (until timeout) |
| 25 | Why long polling? | Hold the line open until a job exists |
| 29 | Decoupled creation and execution | Create ≠ execute. Queue absorbs bursts and downtime |
| 37 | What if retries hit zero? | Retries > 0 → retry. Retries ≤ 0 → incident |
| 39 | Retry back-off | Breathing room for a down dependency |
| 40 | Variable scoping on complete vs fail | Complete goes UP. Fail stays LOCAL |
| 41 | Why fail a job with variables? | Diagnostics at 0 retries, partial progress at >0 |
| 44 | Fail vs BPMN error | Technical + transient → fail. Business + expected → BPMN error |
| 51 | What happens on timeout? | Timeout → reassign → retries unchanged |
| 52 | Two workers, same job? | First completion wins. Second gets NOT_FOUND |
| 53 | Delivery guarantee | At-least-once → idempotent worker |
| 54 | Idempotency | Run twice, same end state (K-U-C-U techniques in Q55) |
| 57 | Timeout update | REPLACES the deadline from now. Do it early |
| 63 | How streaming works | gRPC stream → gateway aggregates → registered on every broker → random pick → push |
| 66 | Streaming vs polling delivery | Two roads: backlog (polling only) and push (first attempt only) |
| 68 | Streaming backpressure | Buffer fills → not-ready → reroute → else back to broker |
| 76 | Stream or poll? | Latency-critical → stream. Need priority → pull |
| 83 | Priority scope and order | Per partition, FIFO within level, default 0 |
| 87 | Starvation | High priority hogs workers, no aging, add workers |
| 96 | What is job leasing? | Ticket for one activation. Newer activation voids the old one |
| 102 | Is leasing reversible? | Leased once = leased forever. All-lease or none |
| 110 | Full job lifecycle walkthrough | Q4 chain + timeout → reassign |
| 112 | Jobs not being picked up | Type, cluster, worker up, auth, fetchVariables, lease/stream, secrets, incidents |
| 114 | How to scale workers | More instances + tune + stream + watch activated − handled |
| 115 | Payment without double charge | Idempotency key + check-before-act + lease + right timeout |

**Tier 2: one clear sentence each (shows you are current):** Q17 and Q90 tags, Q79 and Q82 and Q84 priority basics, Q95 and Q97 lease basics, Q47 to Q49 job result, Q62 streaming overview, Q70 detecting backpressure, Q111 why pull-based.

**Tier 3: only if time is left:** Q10 length limits, Q24 secrets, Q71 to Q75 server metrics, actuator and proxy troubleshooting, Q89 pre-8.10 jobs, Q103 to Q108 leasing recovery and rollback details.

---

## 1. Job Worker and Job Basics

**Q1. What is a job worker?**
A service (your code) that performs a particular piece of work for a task in a process. Each time that work is needed, Zeebe represents it as a job.

🪝 **Hook:** Worker = your code. Job = unit of work. Engine only tracks, never executes.

**Q2. What is a job?**
The unit of work Zeebe creates when the process reaches a job-based element (a service task, for example). The instance waits until the job is completed.

**Q3. Which BPMN elements create jobs?**
Service tasks, send tasks, and script or business rule tasks when implemented as job workers. Listeners (execution and user task listeners) also run through jobs. Each activity inside an ad-hoc sub-process also runs as a job, which is how AI agent tool calls are executed.

🪝 **Hook:** Service, Send, Script/BusinessRule (as workers), Listeners, Ad-hoc activities.

**⭐ Q4. What happens in the engine when a process instance reaches a service task?**
A job is created, the instance pauses at that task, a worker with a matching job type activates it, does the work, and sends `complete` (or `fail`). Then the task completes and the instance moves on.

🪝 **Hook:** Reach → create job → pause → worker activates → work → complete/fail → continue.

**Q5. Does the engine execute your business logic?**
No. The engine only creates, queues and tracks jobs. Your worker, running in your own application, executes the logic.

🪝 **Hook:** Engine tracks. Your app executes.

**Q6. How do AI agent tool calls relate to job workers?**
Each activity inside an ad-hoc sub-process acts as a tool and executes as a job, the same mechanism as any other task. So job semantics (retries, timeouts, idempotency) apply to agent tool calls too.

---

## 2. Job Properties

**Q7. List the properties of a job.**
Type, custom headers, key, variables, and tags.

🪝 **Hook:** T-H-K-V-T: Type, Headers, Key, Variables, Tags.

**Q8. What is the job type and who defines it?**
It names the kind of work and is set on each task in the process model. Workers reference it to ask for the jobs they can perform.

**⭐ Q9. Is the job type case-sensitive?**
Yes (if the underlying operating system is). `orderProcess` and `OrderProcess` refer to different workers. A classic cause of "my jobs are not being picked up".

🪝 **Hook:** Type = exact match. Case and spelling are the #1 'jobs sit idle' cause.

**Q10. Are there length limits on the job type?**
Yes, and they depend on the secondary storage backend: up to 32,768 characters with Elasticsearch/OpenSearch, and up to 256 characters with RDBMS. If you use or might move to RDBMS, keep types within 256.

🪝 **Hook:** RDBMS 256 | Elasticsearch/OpenSearch 32,768.

**Q11. Can the job type be dynamic?**
Yes, it can be a static value or a FEEL expression evaluated when the job is created (for example `= "order-" + priorityGroup`). The same is true for user task listener types.

**Q12. What are custom headers and when are they useful?**
Static metadata defined in the process model, passed with the job. They let you build one reusable worker configured per task. Example: a "notify Slack" worker reads the channel name from a header.

🪝 **Hook:** Headers configure one reusable worker per task.

**⭐ Q13. Custom headers vs variables: what is the difference?**
Headers are static configuration defined in the model. Variables are runtime business data of the process instance. Use headers for "how to behave", variables for "what to work on".

🪝 **Hook:** Headers = HOW (static, in the model). Variables = WHAT (runtime data).

**Q14. What is the job key used for?**
It uniquely identifies the job and is used to send back the result (complete) or report failure (fail).

**Q15. What variables does a worker receive?**
The process instance's contextual data that it requested. By default all, or only those listed in `fetchVariables`.

**⭐ Q16. Why should you set `fetchVariables`?**
If you leave it empty, every variable of the process instance is sent. Fetching only what you need reduces payload size, network cost and memory, and avoids leaking unnecessary data to workers.

🪝 **Hook:** Fetch only what you need: lighter payload, less memory, less exposure.

**Q17. What are job tags?**
Immutable labels copied from the process instance when the job is created (for example `reference:1234`, `team:accounting`, `trace-id:3004`). Workers can read them for custom logic, tracing or routing context.

🪝 **Hook:** Tags: immutable snapshot, copied once at job creation.

---

## 3. Requesting Jobs

**Q18. How do workers get jobs?**
By requesting them: either polling at a regular interval (optionally long polling) or streaming. Zeebe never pushes to a worker that has not asked, except through opened streams.

**⭐ Q19. What parameters can be set when requesting jobs?**
- **Worker**: an identifier used for auditing.
- **Timeout**: how long the job is assigned to this worker.
- **MaxJobsToActivate**: maximum jobs returned by the request.
- **FetchVariables**: list of variable names needed.

🪝 **Hook:** W-T-M-F: Worker, Timeout, MaxJobsToActivate, FetchVariables.

**Q20. What does "activated" mean?**
A job is activated from the moment it is handed to a worker until it is completed, failed, or its activation times out.

🪝 **Hook:** Activated = handed out until complete, fail or timeout.

**⭐ Q21. If many workers request the same job type, can the same job go to two of them?**
Not at the same time normally. Zeebe sends each job to only one worker. Many workers on one type is the standard way to scale horizontally. (Timeouts can lead to a second activation later, see Section 8.)

🪝 **Hook:** Many workers, one type = scale out. One job goes to one worker (until timeout).

**Q22. What is the purpose of the worker name?**
Auditing and identification. It is also one of the criteria for streams being "logically equivalent" (Section 9).

**Q23. How does `MaxJobsToActivate` influence throughput and memory?**
It caps the batch size per request. Too low means more round trips and lower throughput. Too high risks memory pressure and jobs sitting activated (and timing out) while the worker is busy with others.

**Q24. What happens to jobs whose variables contain unresolved secret references?**
They are not handed out until the references are resolved. A waiting job is not returned by the request and does not count against `MaxJobsToActivate`, so jobs behind it are still activated. It becomes available on its own once resolution completes.

🪝 **Hook:** Unresolved secrets: job waits, and is not counted in MaxJobsToActivate.

---

## 4. Long Polling

**⭐ Q25. What problem does long polling solve?**
Without it, a request returns immediately when no jobs exist, so workers loop repeatedly and both worker and server do a lot of unproductive work.

🪝 **Hook:** Long poll = hold the line open until a job exists. No empty loops.

**Q26. How does long polling work?**
The request stays open while no jobs are available and completes when at least one job becomes available (or the request times out).

**Q27. How do you enable it?**
Through the `request-timeout` parameter during job activation (the ActivateJobs call).

**Q28. Is long polling push or pull?**
Still pull (the worker initiates the request). It just avoids empty round trips. True push-style delivery is job streaming.

🪝 **Hook:** Still pull. Streaming is the real push.

---

## 5. Job Queuing and Decoupling

**⭐ Q29. What does "Zeebe decouples job creation from job execution" mean?**
Jobs can be created at the maximum rate whether or not a worker is available. Zeebe queues them until workers ask.

🪝 **Hook:** Create ≠ execute. The queue absorbs bursts and worker downtime.

**Q30. What resilience benefit does queuing give?**
Camunda 8 is highly available, but workers do not need to be. During worker outages, jobs queue up and progress resumes as soon as workers return.

🪝 **Hook:** Engine is HA. Workers need not be.

**Q31. How does queuing protect workers from traffic bursts?**
Because workers pull at their own pace, they control how fast they take on work. A burst of new instances builds a queue instead of overwhelming workers.

**Q32. What would you monitor to know the queue is growing?**
Client-side: activated minus handled job rates. Server-side: backlog and push-failure metrics (Section 9). Sustained growth means scale workers.

---

## 6. Completing and Failing Jobs

**Q33. What are the two outcomes a worker reports?**
`complete job` or `fail job` (plus throwing a BPMN error, covered elsewhere).

**Q34. What does a complete command carry?**
Optionally variables, which are merged into the process instance. This is how the worker exposes its results.

**Q35. What does a fail command carry?**
The number of remaining retries (set by the worker), and optionally an error message, a retry back-off, and variables.

🪝 **Hook:** Fail carries: retries, message, back-off, variables.

**Q36. What happens when you fail a job with remaining retries greater than zero?**
The job is retried and reassigned (immediately, or after the back-off if one is set).

**⭐ Q37. What happens when retries are zero or negative?**
An incident is raised and the job is not retried until the incident is resolved.

🪝 **Hook:** Retries > 0 → retry. Retries ≤ 0 → incident.

**Q38. Who decides the retry count: the engine or the worker?**
The worker, in each fail command (it sets the remaining retries). The initial value comes from the task's retries setting in the model (default 3).

🪝 **Hook:** Worker sets remaining retries on every fail. Model default is 3.

**⭐ Q39. What is retry back-off and why use it?**
A delay before the retry. When a worker talks to an external system that is down, immediate retries will just burn through the retries and cause an incident. Back-off gives the system time to recover. Without it, retry is immediate.

🪝 **Hook:** Back-off = breathing room for a down dependency.

**⭐ Q40. Variable scoping: where do variables go when completing vs failing a job?**
Complete: variables propagate from the task's scope up to its higher scopes. Fail: variables are created only in the task's local scope.

🪝 **Hook:** Complete goes UP the scopes. Fail stays LOCAL.

**⭐ Q41. Why would you fail a job with variables?**
Two use cases: (1) when setting retries to zero to raise an incident, attach diagnostic details for whoever analyses it; (2) when a worker finishes only part of the work, fail with positive retries and variables saying which parts are done, so the next worker resumes where the first stopped.

🪝 **Hook:** Two uses: (1) diagnostics at 0 retries (2) partial progress at >0 retries.

**Q42. How would you implement partial progress across retries?**
Fail the job with remaining retries greater than zero and variables recording the finished parts. The next activation reads those variables and continues. Complete only when all parts are done.

🪝 **Hook:** Fail + progress variables + positive retries → next worker resumes.

**Q43. Design question: worker calls a flaky downstream API. What do you do on failure?**
Fail with decremented retries and an exponential retry back-off, include the error message, and let the incident trigger when retries run out. For business-level, expected failures, throw a BPMN error instead of failing the job.

🪝 **Hook:** Fail + exponential back-off + message. Business case → BPMN error instead.

**⭐ Q44. Failing a job vs throwing a BPMN error: when each?**
Fail for technical, possibly transient failures (retry, then incident). BPMN error for expected business outcomes that the model handles through a boundary error event.

🪝 **Hook:** Technical + transient → fail. Business + expected → BPMN error.

**Q45. Can workers fail with a huge variable payload?**
Avoid it. Variables travel with the command and get stored, so keep them small and relevant.

---

## 7. Job Result (Corrections and Denial)

**Q46. What is a job result?**
A structured outcome a worker can attach when completing a job, used for user task listener jobs.

**Q47. What two things can a job result define?**
Corrections (update user task attributes such as assignee, due date, follow-up date, candidate users, candidate groups, priority before the transition is finalized) and denial (reject the lifecycle transition, roll the task back, and discard earlier listeners' corrections).

🪝 **Hook:** Corrections = edit task data. Denial = roll back and discard corrections.

**Q48. Can corrections and denial be combined in one completion?**
No. If both are provided, the completion command is rejected. Either complete with corrections (no denial) or deny (no corrections).

🪝 **Hook:** Correct XOR deny, never both.

**Q49. Do corrections and deny work for normal service task jobs?**
No. They are currently available only for user task listener jobs.

🪝 **Hook:** User task listener jobs only.

**Q50. Why is combining correction and deny contradictory?**
Denial discards corrections by design, so supplying both makes no logical sense. The engine rejects it rather than guessing.

---

## 8. Timeouts, At-Least-Once, Idempotency

**⭐ Q51. What happens when a worker does not complete or fail a job before the timeout?**
Zeebe reassigns the job to another worker. This does not change the remaining retries count.

🪝 **Hook:** Timeout → reassign → retries unchanged.

**⭐ Q52. Can two workers work on the same job simultaneously?**
Yes, after a timeout reassignment the original worker may still be running. Only one completion wins. The other complete command is rejected with a NOT FOUND error.

🪝 **Hook:** Duplicate possible. First completion wins. Second gets NOT_FOUND.

**⭐ Q53. What delivery guarantee does Zeebe give for jobs?**
At-least-once. A job may be delivered more than once.

🪝 **Hook:** At-least-once → worker must be idempotent.

**⭐ Q54. What does at-least-once imply for your worker code?**
It must be idempotent: running it again for the same job must preserve the correct application state. For example, use an idempotency key (the job key or a business key) when calling external systems, and check before inserting.

🪝 **Hook:** Run twice, same end state.

**Q55. Give concrete idempotency techniques.**
Idempotency keys on downstream API calls, unique constraints in the database, "upsert" instead of "insert", checking whether the side effect already happened, and recording processed job keys.

🪝 **Hook:** K-U-C-U: idempotency Key, Unique constraint, Check-before-act, Upsert.

**Q56. How do you choose a good job timeout?**
Longer than the typical execution time plus margin, but not so long that a crashed worker blocks the task for ages. Too short causes duplicate processing, too long delays recovery.

🪝 **Hook:** Typical duration + margin. Update the timeout if unsure.

**⭐ Q57. What is the timeout update feature and when is it needed?**
You can change a job's timeout while it is running (`UpdateJobTimeout`). Needed for jobs with unpredictable duration (five minutes to 24+ hours) or long jobs where you want fast recovery if the worker dies.

🪝 **Hook:** UpdateJobTimeout REPLACES the deadline from now (extend or shorten). Do it early.

**Q58. Does UpdateJobTimeout add to or replace the timeout?**
It replaces: the duration you pass becomes the new timeout counted from now. So it can extend or shorten the deadline.

**Q59. Best practice when extending a timeout?**
Do it early with a buffer. Updating at the last second risks the job timing out in between.

**Q60. You see NOT_FOUND on completing a job. What does it mean and what do you do?**
Most likely the job timed out and was completed by another activation (or no longer exists). Treat it as expected under at-least-once, log it, and do not blindly retry.

🪝 **Hook:** NOT_FOUND = someone else won. Log it, don't blindly retry.

**Q61. Does a timeout consume a retry?**
No. Only explicit fail commands change the remaining retries.

🪝 **Hook:** Only an explicit fail changes retries.

---

## 9. Job Streaming

**Q62. What is job streaming?**
Jobs are pushed to workers automatically as they become activatable, with no polling round trip, which greatly cuts latency.

**⭐ Q63. How does it work technically?**
The worker opens a long-lived unidirectional gRPC stream from client to gateway. The gateway aggregates logically equivalent streams and registers each aggregated stream with every broker. When a job becomes activatable and a stream exists for its type, the broker picks a random stream, activates the job and pushes it. The gateway then picks a random client of that stream and forwards it.

🪝 **Hook:** Worker opens gRPC stream → gateway merges equivalent streams → registers on every broker → broker picks a random stream → push.

**Q64. What makes two streams "logically equivalent"?**
Same job type, same worker name, same job activation timeout, and same fetch variables.

🪝 **Hook:** T-W-T-F: job Type, Worker name, Timeout, Fetch variables.

**Q65. How is load distributed among streams and clients?**
Randomly with uniform distribution. It evenly spreads load as long as the set of streams stays stable.

**⭐ Q66. Job streaming vs polling: how do they differ in delivery?**
They are separate delivery paths, not two ways to drain one queue. Jobs with no registered stream wait in the ACTIVATABLE backlog, which only polling (long polling via ActivateJobs) serves. A pushed job bypasses the backlog only on its first delivery attempt. If the push fails or the job times out, it goes back to the backlog like any other job.

🪝 **Hook:** Two roads: backlog (polling only) and push (first attempt only). Failed push → back to backlog.

**Q67. What happens to jobs created while no stream is open?**
They queue in the ACTIVATABLE backlog and need a polling worker (or a later reopened path as described above) to be served.

**⭐ Q68. How does backpressure work in streaming?**
Workers rely on gRPC (HTTP/2) flow control. Pushed jobs are buffered in the gateway. The gateway only sends what the client can consume. If send buffers fill, the client is marked not-ready. The gateway then tries another logically equivalent worker. If none can take it, the job returns to the broker, which may try another gateway with an equivalent worker.

🪝 **Hook:** Gateway buffer fills → client not-ready → reroute to equivalent worker → else back to broker.

**Q69. How would you implement backpressure in a custom client?**
Stall the underlying HTTP/2 transport: block the thread running the gRPC stream (Java) or suspend the coroutine (Kotlin, Go). Then the gateway's send buffers fill and backpressure applies. Test by simulating a very slow worker and generating many jobs, then check server metrics or many `Job.YIELD` commands in the log.

**Q70. How do you detect backpressure client-side?**
Subtract the handled-jobs rate (`camunda.client.worker.job.handled`) from the activated-jobs rate (`camunda.client.worker.job.activated`) to estimate the queued job rate. If it stays close to `maxJobsActive`, scale the workers. (The older `zeebe.client.worker.job.*` metric names are deprecated.)

🪝 **Hook:** activated − handled ≈ queued. Staying near maxJobsActive = scale out.

**Q71. How do you detect it server-side?**
The broker metric for failed push attempts with code BLOCKED, `zeebe_broker_jobs_push_fail_try_count_total{code="BLOCKED"}`. A sustained high rate suggests scaling workers. It does not say which worker deployment, so prefer client metrics.

🪝 **Hook:** Server signal: push fail with code BLOCKED, high and sustained.

**Q72. What do you check if you see regular 504 timeouts with streaming?**
A reverse proxy or load balancer between worker and gateway is probably closing the idle stream. Configure the proxy timeouts per the job streaming guide.

🪝 **Hook:** 504s → a proxy is closing the idle stream.

**Q73. Name metrics useful for troubleshooting streams.**
Gateway: `job_stream_push_total`, `job_stream_clients`, `job_stream_streams`, `job_stream_servers` (should equal the number of brokers), `job_stream_push_fail_try_total`. Broker: `jobs_pushed_count_total`, `open_job_stream_count`, `jobs_push_fail_try_count_total`.

**Q74. What is the jobstreams actuator endpoint?**
`/actuator/jobstreams` on the monitoring port (default 9600). It shows registered streams: `client` entries are streams opened on the gateway, `remote` entries are the aggregated gateway streams on each broker.

**Q75. Workers are open for a type but jobs are not activated. How do you troubleshoot?**
Check `/actuator/jobstreams`: first find the stream as a client stream on a gateway, then grab its ID and verify it appears as a consumer of a remote stream on each broker. Not on the gateway: restart the worker. Not on a broker: indicates a bug, workaround is restarting the gateway (causes some interruption).

🪝 **Hook:** Gateway client stream? → broker remote stream? Missing at gateway: restart worker. Missing at broker: bug, restart gateway.

**⭐ Q76. When would you choose streaming over polling?**
When latency matters and you want jobs immediately. Polling or long polling is still fine for moderate load and simple setups. Remember that streaming ignores job priority.

🪝 **Hook:** Latency-critical → stream. Need priority → pull.

**Q77. How do streaming and leasing interact?**
A leased job only matches streams opened with a lease request. A stream opened without a lease only matches unleased jobs.

🪝 **Hook:** Leased jobs ↔ lease-opened streams only.

**Q78. How do streaming and secrets interact?**
If a job has unresolved secret references, the broker requests resolution first and pushes the job only after it resolves.

---

## 10. Job Prioritization

**Q79. Why use job prioritization?**
For mixed-urgency workloads, so time-sensitive jobs are activated before lower-priority ones.

🪝 **Hook:** Priority changes ORDER only, not retry/fail/complete.

**Q80. Does priority change retry, failure or completion semantics?**
No. It only affects the order in which jobs are activated for workers.

**Q81. Does it need worker configuration?**
No. Ordering is automatic once a job has a priority. Higher priority activates first when a job pull method is used.

**Q82. Where can you define priority?**
On the process as a default (`zeebe:jobPriorityDefinition` in the process `extensionElements`) and on supported job-creating tasks as an override (service tasks, send tasks, and script or business rule tasks implemented as job workers). Task-level overrides the process default.

🪝 **Hook:** Process default, task override (task wins).

**⭐ Q83. Is priority global or per partition?**
Per partition, not global across the cluster. Within a partition, higher priority goes first, and same priority is FIFO.

🪝 **Hook:** Priority: per partition, FIFO within a level, default 0.

**Q84. What is the default priority and what values are allowed?**
Default is 0. Any signed 32-bit integer is accepted with no fixed bounds like 0-99.

**Q85. Can priority be dynamic?**
Yes, a FEEL expression, evaluated when the job is created and stored as an integer on the job.

🪝 **Hook:** Static int, or FEEL evaluated at job creation.

**Q86. What if the priority FEEL expression is invalid?**
Invalid at deployment: deployment fails. Fails at runtime (for example, missing variable): an incident is raised and the job is not created. Fix by supplying the variable and resolving the incident in Operate.

🪝 **Hook:** Bad at deploy → deployment fails. Bad at runtime → incident, no job.

**⭐ Q87. What is the starvation risk?**
Low-priority jobs can starve if workers are always busy with higher-priority ones. Camunda provides no starvation mitigation, fairness guarantees, or priority aging. Fix by adding worker capacity or revising priorities.

🪝 **Hook:** High priority hogs workers → low starves. No aging, so add workers.

**Q88. What is the job streaming limitation for priority?**
Streaming activates jobs as they are created and ignores priority. Combining pulling and streaming for the same type negates prioritization benefits.

🪝 **Hook:** Streaming ignores priority.

**Q89. What about jobs created before 8.10?**
They have no stored priority and are treated as priority 0 for execution. Priority-based filter or sort APIs exclude them, so review such queries before upgrading.

🪝 **Hook:** Pre-8.10 jobs = priority 0, excluded from priority queries.

---

## 11. Tags

**Q90. How do tags get onto a job?**
When a BPMN element is activated and creates a job, the job receives a snapshot copy of all the process instance's tags at that moment.

**Q91. Can tags be changed after job creation?**
No, they are immutable on the job. Not added, modified or removed.

🪝 **Hook:** Tags are immutable once on the job.

**Q92. Are tags case-sensitive?**
Yes. `Priority:High` and `priority:high` differ.

**Q93. When exactly are tags copied?**
Exactly once, when the job is created. Jobs inherit the complete tag set of their process instance.

**Q94. Practical uses of tags for workers?**
Passing a business reference, owning team, or trace ID to workers for logging, routing, or correlation without adding variables.

---

## 12. Job Leasing

**Q95. What is a job lease?**
An opt-in, opaque token that fences one specific activation of a job. It lets a worker prove its activation is still the current one.

**⭐ Q96. What problem does it solve? Give an example.**
Stale completions. Credit check example: worker A is about to approve, but the deadline passes and Zeebe reassigns the job to worker B, which sees new negative evaluation data and rejects. Without a lease, Zeebe only checks that the job is still activated, so A's stale approval can win if it arrives first. With a lease, A's token became stale when B's activation superseded it, so Zeebe rejects it regardless of arrival order.

🪝 **Hook:** Lease = ticket for one activation. A newer activation voids the old ticket.

**Q97. How do you use leasing?**
Set `withLease(true)` when activating jobs. Each activated job comes with a `jobLeaseToken`. Pass it back when completing, failing or throwing an error.

🪝 **Hook:** withLease(true) → jobLeaseToken → pass back on complete/fail/throw.

**Q98. Does the lease token identify the job?**
No, it identifies a specific activation of the job.

**Q99. What happens if the token is missing or wrong?**
Complete, fail and throw-error on a leased job are rejected with `INVALID_STATE`.

🪝 **Hook:** Missing or wrong token → INVALID_STATE.

**Q100. Is a lease required to update timeout, retries or priority?**
Never required, but validated if supplied. This keeps operator and bulk updates possible without a lease.

🪝 **Hook:** Update timeout/retries/priority: token optional, validated if given.

**Q101. How should a worker treat a lease-mismatch rejection?**
As expected, not an error: another activation has superseded yours. Do not retry the command and log at debug level.

🪝 **Hook:** Mismatch is expected. No retry, debug log.

**⭐ Q102. Is leasing reversible?**
No. Once a job has been leased, Zeebe never serves it to a non-leasing worker of that type again. A non-leasing poll or stream silently skips it.

🪝 **Hook:** Leased once = leased forever. Keep the fleet all-lease or none.

**Q103. What symptom shows up if all leasing workers are stopped?**
Process instances look stuck with no incident. The operator signal is the `skipped` action on the `zeebe.job.events.total` metric.

🪝 **Hook:** Stuck with no incident → check the 'skipped' metric.

**Q104. How do you recover jobs stuck as leased?**
Redeploy a worker for that type with `withLease` true to drain them, or use process instance modification to terminate and reactivate the element, creating a fresh unleased job.

🪝 **Hook:** Drain with a lease-enabled worker, or modify the instance.

**Q105. What is the rollback risk?**
Rolling back to a non-leasing worker version leaves jobs leased in the interim permanently unavailable to it. Drain in-flight leased jobs first.

🪝 **Hook:** Drain leased jobs before rollback.

**Q106. Recommended fleet approach?**
Homogeneous per job type: all workers request a lease or none do. Mixed fleets are only a transitional state (during a rollout). Watch the `skipped` metric.

**Q107. How does the Java client simplify leasing?**
When you build the command from the activated job object (`newCompleteCommand(job)`), the client carries the job's lease token automatically. If you build it from the job key, you pass the token explicitly.

**Q108. How does agentic orchestration use leasing?**
An agent worker reports its reasoning as an agent instance update tied to its lease token. If a later activation supersedes it and completes, Zeebe discards the superseded activation's pending update and commits the winner's, so contradicting reasoning from a retry is never mixed in.

**Q109. Leasing vs idempotency: is one enough?**
They complement each other. Idempotency makes repeated execution safe. Leasing ensures only the latest activation's result is accepted. For decisions that can change between activations, leasing is the stronger guard.

🪝 **Hook:** Idempotency = safe repeat. Lease = only the latest activation wins.

---

## 13. Scenario, Design and Cross-Cutting Questions

**⭐ Q110. Walk me through the full lifecycle of a job from creation to completion.**
Process reaches the task, job created and queued (or pushed to an open stream), worker activates it (poll or stream) with timeout and fetchVariables, worker does the work, sends complete (with variables) or fail (retries, back-off), the engine merges variables, completes the task, and the instance continues. On timeout the job is reassigned.

🪝 **Hook:** Same chain as Q4, plus: timeout → reassign.

**Q111. Why is Zeebe pull-based for jobs, and what trade-off does that bring?**
Workers control their own rate (resilience, burst protection, no need for HA workers). The trade-off is latency from polling, which long polling and streaming reduce.

🪝 **Hook:** Pull = worker controls its rate. Cost is latency (fixed by long poll or stream).

**⭐ Q112. Your jobs are created but nothing is processing them. Checklist?**
Job type spelling and case, worker connected to the right cluster and tenant, worker actually running and authorized, `fetchVariables` or lease mismatches, streaming-only worker with jobs in backlog, secrets unresolved, priority or backpressure, proxies closing streams, incidents.

🪝 **Hook:** Check: type spelling, cluster/tenant, worker up, auth, fetchVariables, lease/stream mismatch, secrets, incidents.

**Q113. A job keeps timing out but the work actually finishes. What do you do?**
Increase the timeout or use UpdateJobTimeout while working, make the worker idempotent, and check for duplicate processing and NOT_FOUND on completion.

🪝 **Hook:** Right-size or update the timeout + idempotent + expect NOT_FOUND.

**⭐ Q114. How do you scale job workers?**
Run more instances for the same job type (Zeebe gives each job to one worker), tune `maxJobsActive` and threads, use streaming for latency, and monitor activated-minus-handled to decide when to scale.

🪝 **Hook:** More instances + tune maxJobsActive/threads + stream + watch activated − handled.

**⭐ Q115. How do you design a worker for a payment call that must not double charge?**
Idempotency key per job (job key or business key) on the payment API, check-before-act, store results, optionally leasing so only the latest activation can complete, and sensible timeout plus timeout updates.

🪝 **Hook:** Idempotency key + check-before-act + lease + right timeout.

**Q116. Where do you handle business errors vs technical errors?**
Business errors: BPMN error from the worker, caught by boundary error event in the model. Technical: fail with retries and back-off, incident at zero retries.

🪝 **Hook:** Business → BPMN error. Technical → fail and retry.

**Q117. How would you build one reusable worker for many tasks?**
Use custom headers for per-task configuration (channel, template, endpoint), keep the type generic, and read variables via `fetchVariables`.

🪝 **Hook:** Generic type + headers for per-task config.

**Q118. Job worker vs connector: when do you choose which?**
Connector for common, prebuilt integrations (HTTP, messaging, etc.), job worker for custom application logic and full control. (Covered in the separate "Connectors vs job workers" page.)

**Q119. How do you secure and observe workers?**
Authenticate the client, keep variables minimal, use tags for tracing context, export client metrics (activated, handled), and monitor incidents in Operate.

**Q120. If the engine is highly available, why don't workers have to be?**
Because jobs queue in Zeebe. Worker downtime delays processing but loses nothing. Work resumes when workers return.

🪝 **Hook:** Jobs queue in Zeebe: downtime delays work, never loses it.

**Q121. What are the most common production mistakes with job workers?**
Not idempotent, no back-off on flaky dependencies, fetching all variables, wrong-case job types, timeouts too short or too long, ignoring NOT_FOUND semantics, mixing polling and streaming while expecting priorities, mixed leasing and non-leasing fleets, ignoring backpressure metrics.

🪝 **Hook:** Not idempotent, no back-off, fetch-all, wrong case, bad timeouts, ignoring NOT_FOUND, poll+stream with priority, mixed lease fleet.

---

## Quick-Revise Sheet (one page for your notebook)

- **Job** = unit of work. **Type** = routing key (case-sensitive; 256 vs 32,768 char limit by storage).
- **Request**: worker name, timeout, maxJobsToActivate, fetchVariables.
- **Long polling** keeps request open until a job exists (`request-timeout`).
- **Queueing** decouples creation from execution; workers need not be HA.
- **Complete** merges variables upward. **Fail** sets remaining retries, optional back-off, variables stay local. **Retries <= 0** means incident.
- **Timeout** reassigns the job without changing retries. **At-least-once** means idempotent workers. Late completer gets NOT_FOUND.
- **UpdateJobTimeout** replaces the deadline (extend or shorten), do it with a buffer.
- **Streaming** pushes jobs over gRPC stream, random distribution, backpressure through HTTP/2, ignores priority, separate path from the polling backlog.
- **Priority** per partition, FIFO within level, default 0, any int32 or FEEL, starvation possible, 8.10 jobs pre-upgrade have none.
- **Tags** are immutable snapshot copies, case-sensitive.
- **Lease** fences one activation, permanent for a job, mismatch gives INVALID_STATE (expected, do not retry), run homogeneous fleets.
- **Job result** (corrections, deny) is for user task listener jobs only and they cannot be combined.
