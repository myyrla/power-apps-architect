# [Flow name]

**Purpose:** what the flow does and for whom.
**Pattern:** instant / event-driven / scheduled / child / HTTP
**Solution:** [solution name] | **Owner:** [service principal or account role]
**Maturity:** prototype / MVP / production
**Validation level:** DRAFT / STATIC_REVIEWED

## Trigger

| Item | Value |
|---|---|
| Trigger (as shown in the designer) | |
| Parameters | |
| Trigger conditions | `@...` |
| Concurrency | off / on, degree N, and why |
| Connection (identity) | connection reference and account role |
| Expected volume | runs per day, peak |
| Loop prevention | |
| While the flow is off | polling (backlog runs later) / webhook (events skipped) |

## Contract (for app or child flows)

Link to or paste the contract (`app-flow-contract-template.md`).

## Variables (initialized at the top)

| Name | Type | Initial value | Purpose |
|---|---|---|---|

## Actions

### Try

1. **[Action display name]** (Connector, Action)
   - Parameter: value or `expression`
   - Run after: default
   - Retry: default / custom
   - Secure inputs/outputs: no / yes

### Catch (run after Try has failed or has timed out)

1. **Filter failed actions** (Filter array) on `result('Try')`
2. ...
3. **Terminate as failed**

### Finally (if needed)

1. ...

## Configuration

| Kind | Name | Value per environment / note |
|---|---|---|
| Environment variable | | |
| Connection reference | | |
| Permission | | |
| License | | |

## Tests

| ID | Case | Expected | Status |
|---|---|---|---|
| T1 | Normal path | | NOT_EXECUTED |

## Assumptions and prerequisites

- 
