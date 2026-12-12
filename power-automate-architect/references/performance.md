# Performance and data volume

Use this when a flow is slow, handles many records, or is likely to grow. Every action consumes requests from the license's allowance, so efficient flows are also cheaper and less likely to be throttled.

## Work only with relevant data

- Filter at the trigger (trigger conditions, Dataverse Filter rows and Select columns, SharePoint Limit columns by view) so irrelevant events never start a run.
- Filter at the action: SharePoint Get items with Filter query (OData) and Top count; Dataverse List rows with Filter rows, Select columns and Row count. Retrieve only the columns used.
- SharePoint Get items and Get files support at most 12 lookup columns; above that the action fails, so select columns explicitly on lists with many lookups.

OData filter examples (internal names must be confirmed):

```
Status eq 'Active'
Created ge '@{addDays(utcNow(), -30)}'
```

## Anti-patterns and alternatives

| Anti-pattern | Why it hurts | Alternative |
|---|---|---|
| Nested Apply to each | Iterations multiply (10 x 10 = 100); limits and time | One loop plus a query that brings related data (Dataverse Expand query), or Filter array / Select on arrays already loaded |
| One action per record for thousands of records | Slow and request-hungry | Batch APIs where the connector supports them; Dataverse CreateMultiple / UpdateMultiple; loop concurrency for independent items |
| Large transformations in a flow (big Excel imports, ETL) | Cloud flows are inefficient for ETL | Dataflows, refreshed and followed up by a flow |
| Get items inside a loop | Repeated remote calls | Get once before the loop, then Filter array inside |
| Condition at the top of the flow instead of a trigger condition | Every event starts and counts a run | Trigger condition |
| Huge Switch with many actions per case | Many skipped actions, hard to read | Child flow per case |
| Variables appended inside a concurrent loop | Race conditions, wrong results | Select / Filter array / Compose, or keep the loop sequential |

## Data operations instead of loops

Many loops can be replaced by data operations, which run as a single action:

- **Select**: reshape an array (choose and rename fields).
- **Filter array**: keep matching items.
- **Join**: turn an array into text.
- **Create HTML table / Create CSV table**: format for e-mails or files.
- **Compose** with expressions such as `length()`, `first()`, `union()`, `intersection()`.

## Parallelism

- Parallel branches run independent steps at the same time; the flow continues when all branches finish. Worth it for independent tasks longer than a few seconds (calls to different systems, approvals that do not block each other).
- Apply to each runs sequentially by default; concurrency can be set from 1 to 50. Higher is not always faster because of queuing and endpoint limits; measure. Concurrency applies only to the top-level loop; nested loops always run sequentially.
- Never set or append variables inside a concurrent loop; use data operations or collect results with Compose and union afterwards.
- Do not parallelize calls to a system that throttles or cannot handle concurrent writes.

## Finding the slow part

- Run history shows the duration of each action; start there.
- Connector throttling (for example, SharePoint's per-connection limit) appears as 429 responses and long retries.
- Check whether time is spent waiting (approvals, delays, Until loops) or working.
- Monitor trends with flow analytics or Application Insights for business-critical flows.
