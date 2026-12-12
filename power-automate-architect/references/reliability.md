# Reliability

Use this for error handling, retries, idempotency, logging, monitoring and limits. By default a failure stops a cloud flow, so anything that must not fail silently needs explicit design.

## Contents

1. Try / Catch / Finally
2. Reading the error
3. Retry policy
4. Idempotency and duplicates
5. Logging, run links and notifications
6. Secure inputs and outputs
7. Limits that shape designs

## 1. Try / Catch / Finally

Scopes plus Configure run after give a try/catch/finally structure:

| Scope | Contains | Run after |
|---|---|---|
| Try | The actual work | (normal) |
| Catch | Build a sanitized error record, log it, notify, compensate if needed, respond to the caller with an error | Try has failed or has timed out |
| Finally | Clean-up that always runs (release a lock, update a status to a final value) | Catch is successful, has failed, is skipped or has timed out (so it runs in both paths) |

End the Catch path with Terminate set to Failed (with a clear message) when the run should count as failed in monitoring; otherwise a handled failure shows as a successful run.

Single risky actions can use Configure run after directly (for example, send a notification if Update item fails).

## 2. Reading the error

Inside Catch, filter the results of the Try scope to the actions that failed:

- Filter array, From: `result('Try')`
- Condition: `@equals(item()?['status'], 'Failed')` (add `TimedOut` with `or(...)` if needed)

Useful fields of each item: `name` (action), `status`, `code`. The `error` and `outputs` fields can contain record contents, e-mails, internal URLs and request bodies, so do not copy them anywhere.

**Sanitized error record (the standard for logs and notifications):**

| Field | Source |
|---|---|
| Reference ID | `guid()` generated in Catch, also returned to the caller and shown to the user |
| Flow and run link | `workflow()` (see section 5) |
| Failed step | `name` of the failed action |
| Error code | `code` / status code |
| Error kind | Mapped by the flow: validation, permission, not found, throttling, timeout, unexpected |
| Summary | A short text written by the flow, not copied from the error |
| Record reference | The record ID, never its contents |

Anyone who needs the full details opens the run through the link, where access is controlled by the flow's permissions; turn on secure inputs and outputs on actions that handle sensitive data so even the run history does not expose it.

## 3. Retry policy

- Many connector actions retry transient failures automatically. Default policies depend on the license profile: up to 2 retries on Low, up to 12 on Medium and High, at exponentially increasing intervals (see the limits page for exact values).
- Configure the policy in the action's Settings: none, fixed interval or exponential interval (prefer exponential), with count and interval. Retry limits: up to 90 attempts, delay between 5 seconds and 1 day.
- Turn retries off, or make the action idempotent, when repeating it has side effects (sending a message, creating a record without a unique key).
- Total time spent retrying counts toward any 120-second response window.

## 4. Idempotency and duplicates

Flows run twice more often than people expect: resubmitted runs, retries, a user clicking twice, a trigger firing for two quick edits. Design so that a second run does no harm:

- Carry an operation ID (from the app, or the triggering item's ID plus its version or modified date) and check whether it was already processed before creating anything.
- Prefer "update to state X" over "toggle" or "increment".
- Use unique keys or alternate keys at the data source where available, and check before create.
- Put a state field on the record and only act when it is in the expected state (this also prevents loops, see `triggers.md`).
- Before resubmitting a failed run, check that error handling addresses the original failure, that inputs still exist and are valid, and whether earlier actions already sent e-mails or created records.

Several actions across systems are never one transaction. For multi-step updates, decide what happens when step 3 fails after step 2 succeeded: compensate (undo), mark the record for retry, or alert someone.

## 5. Logging, run links and notifications

- Build a link to the current run for error notifications. Parse the output of `workflow()` and compose:

```
https://make.powerautomate.com/environments/@{workflow()?['tags']?['environmentName']}/flows/@{workflow()?['name']}/runs/@{workflow()?['run']?['name']}
```

  Check the result once in a real run; Microsoft's guidance shows a variant that parses `workflow()` with Parse JSON first.

- Log failures in a store the team monitors (a SharePoint list, a Dataverse table, Application Insights) using only the sanitized error record above. Restrict who can read the log, and keep it no longer than needed.
- The service already e-mails flow owners about some failures (broken connections, throttling); do not rely on that alone for business-critical flows.
- Avoid excessive custom logging: every action consumes requests and adds time.

## 6. Secure inputs and outputs

Run history shows the inputs and outputs of every action to anyone who can see the run. For actions handling passwords, tokens, personal data or confidential content, turn on Secure inputs and Secure outputs (Settings, Security). Never type secrets into actions; use environment variables backed by Azure Key Vault. Secure the When an HTTP request is received trigger with Microsoft Entra ID authentication and restrict who can call it.

## 7. Limits that shape designs

From the Power Automate limits page (check it for the user's license and current values):

| Limit | Value |
|---|---|
| Run duration (including pending approvals) | 30 days |
| Run history retention | 30 days |
| Synchronous response to an app or parent flow | 120 seconds |
| Actions per flow | 500 |
| Nesting depth | 8 |
| Switch cases | 25 |
| Variables per flow | 250 |
| Apply to each items | 5,000 (Low profile), 100,000 (others) |
| Apply to each concurrency | default 1, up to 50 |
| Until iterations | default 60, up to 5,000 |
| Trigger concurrency | 1 to 100 when on (default 25) |
| Message size | 100 MB (1 GB with chunking) |
| Characters per expression | 8,192 |
| Recurrence interval | 60 seconds to 500 days |

License performance profiles (Low, Medium, High) also set daily request limits and retry defaults. Per the limits page, Low covers Free, Microsoft 365 plans, Power Apps Plan 1 and per-app plans, Power Automate Plan 1 and trials; Medium covers Power Automate Premium, Power Apps per user and Plan 2, and flows triggered from Power Apps (including their manual and child flows); High covers Process and per-flow licenses. Confirm on the page, since the mapping changes over time. Flows that exceed throughput limits are slowed, and turned off after 14 days above the limit.
