# Review and testing

Use this to review an existing flow, diagnose a failing one, or plan tests for a new one.

## What to ask for

A description of the flow, screenshots of the designer, an exported definition, or the specification, with real data removed. For a failure: the exact error message, the failing action, and the run's inputs and outputs with sensitive values replaced. Never ask for credentials, connection details or full run histories with personal data.

For reviewing many flows at once from a solution export, Microsoft's Power CAT team publishes a separate tool (powercat-overflow in the microsoft/power-cat-skills repository) that checks flows against Microsoft's coding guidelines; mention it when it fits.

## Review checklist

**Architecture**
- Should this be a flow at all? Is logic in the right place (app, data source, flow, dataflow)?
- One responsibility per flow; child flows for reused logic; solution-aware for production.

**Trigger**
- Right trigger for the need; trigger conditions or filters instead of a top-level Condition.
- Loop risk when the flow writes to the item or row it listens to.
- Concurrency setting justified; behaviour while the flow is off.

**App integration** (when called from an app)
- Contract defined; response within 120 seconds or asynchronous design.
- Status and safe message returned in both success and failure paths.
- Inputs validated in the flow.

**Reliability**
- Try/Catch(/Finally) around work that changes data; Terminate as Failed when appropriate.
- Retry policies sensible; no automatic retries on non-idempotent actions.
- Safe to run twice; partial failures handled.
- Failures logged with run link and someone notified.

**Security and governance**
- No secrets in actions; environment variables and Key Vault for configuration and secrets.
- Secure inputs/outputs on sensitive actions.
- Connection identities appropriate; least privilege.
- Premium connectors, HTTP and approvals flagged for licensing; DLP compatibility.
- HTTP triggers authenticated.
- Recipients of approvals, e-mails and shared data come from an authorized source, not from fields the requester can edit; values that select the recipient (area, category, cost center) are validated against what the requester is authorized for.
- Logs and notifications contain only sanitized error records (reference ID, step, code, summary), never raw error bodies or record contents.

**Performance**
- Only relevant data retrieved; no nested loops; no Get inside loops; batch or data operations where possible.
- Concurrency in loops only for independent work, no variables appended concurrently.
- Within limits (actions, nesting, loop sizes, run duration).

**Maintainability**
- Actions renamed meaningfully; notes where intent is not obvious.
- Variables initialized at the top; no magic values that belong in environment variables.

## Findings

Classify each finding by severity (Critical, High, Medium, Low, Improvement) and confidence (Confirmed, Probable, Potential, Unverified), separately. Give each an ID (`FLW-001`), location (action name), evidence, impact, recommendation and how to validate the fix. Do not rate every missing retry as critical; impact depends on what the flow does. Report the verdict (APPROVED, APPROVED_WITH_RECOMMENDATIONS, NEEDS_CORRECTION, BLOCKED, INSUFFICIENT_EVIDENCE) and the validation level it rests on. Use `assets/flow-review-report-template.md`.

## Diagnosing a failing flow

1. Find the first failed action in the run (later failures are usually consequences).
2. Read its status code and message: 400 (bad input, often a wrong column name or type), 401/403 (connection identity or permissions), 404 (item, list or site not found, often an environment-specific value), 429 (throttling), 502/504 (timeouts upstream).
3. Check what changed: the flow, the data source schema, permissions, connections, DLP policy, license.
4. For "the flow did not run at all": trigger conditions, flow turned off or suspended (DLP), connection broken, trigger on the wrong list or environment, polling delay.
5. Propose the most likely cause with evidence, a quick test to confirm it, and the fix. Do not repeat a fix the user already tried.

## Testing

Tools:

- **Flow Checker**: run it before testing; fix errors and warnings, but still test.
- **Test pane**: manual tests (perform the triggering action) and automatic tests (reuse a recent trigger) after the first manual run.
- **Static results**: mock an action's output to test without calling the real system or to simulate failures; actions with static results show a beaker icon. Turn them off before going live.
- **Resubmit**: re-run a past run; check side effects and that inputs are still valid first.

Test cases to include for every flow that changes data:

| ID | Case | Expected |
|---|---|---|
| T1 | Normal path | Correct result, status updated, run succeeded |
| T2 | Missing or invalid input | Clear error, nothing partially written |
| T3 | Downstream failure (simulate with static results) | Catch runs, failure logged, caller informed, run marked failed |
| T4 | Same event twice | No duplicate records or messages |
| T5 | Change made by the flow itself | No new run (no loop) |
| T6 | Volume (realistic maximum items) | Within time and limits |
| T7 | Permissions (user without access, when relevant) | Denied cleanly |

Mark tests NOT_EXECUTED until the user reports results; never mark them passed without evidence.
