# Expressions

Cloud flow expressions use the Workflow Definition Language (the same function library as Azure Logic Apps). In expression fields they are written without the leading `@`; in trigger conditions and inside text fields they appear as `@...` or `@{...}`. Check the functions reference when unsure, and never invent a function.

## Safe access

Use `?` to read properties that may be missing, so a null does not fail the run:

```
triggerOutputs()?['body/Title']
triggerBody()?['text']
body('Get_item')?['Status']?['Value']
outputs('Compose_payload')
items('Apply_to_each')?['ID']
```

Action names in expressions use underscores for spaces (`Get_item` for "Get item"). Renaming an action updates references in the designer, but expressions typed elsewhere (trigger conditions, documentation) must be updated by hand.

Fall back when a value is empty:

```
coalesce(triggerOutputs()?['body/Comments'], '')
if(empty(body('Get_item')?['DueDate']), 'No due date', body('Get_item')?['DueDate'])
```

## Comparisons and logic

```
equals(a, b)
not(equals(a, b))
and(cond1, cond2)
or(cond1, cond2)
greater(a, b)          less(a, b)
contains(text, 'value')
empty(value)
```

`equals` is type-sensitive: compare numbers with numbers (`int()`, `float()`) and text with text (`string()`), and normalize case with `toLower()` when comparing text entered by people.

## Dates and time zones

Flows run in UTC. Convert before showing or comparing local dates:

```
utcNow()
addDays(utcNow(), 7)
convertTimeZone(utcNow(), 'UTC', 'E. South America Standard Time', 'yyyy-MM-dd')
formatDateTime(triggerOutputs()?['body/DueDate'], 'dd/MM/yyyy')
dayOfWeek(utcNow())
```

- Date-only columns can shift by a day when converted naively; confirm how the source stores them.
- Time zone IDs are Windows names (for example `E. South America Standard Time` for Brasília time); confirm the right one for the user.
- Business days need an agreed calendar; never assume holidays are excluded.

## Text and data

```
concat('REQ-', formatDateTime(utcNow(), 'yyyyMMdd'), '-', triggerOutputs()?['body/ID'])
split(text, ';')
join(array, ', ')
length(array)
first(array)            last(array)
json(text)              string(object)
int('42')               float('3.5')
guid()
```

Parse JSON needs a schema; generate it from a sample payload and then loosen the types of fields that can be null (use `["string", "null"]`), or runs fail on missing values.

## Run information

```
workflow()?['tags']?['environmentName']
workflow()?['name']
workflow()?['run']?['name']
result('Try')
```

See `reliability.md` for how to use them in error handling.

## Trigger condition examples

```
@equals(triggerOutputs()?['body/Status/Value'], 'Submitted')
@greater(triggerOutputs()?['body/Amount'], 100)
@not(empty(triggerOutputs()?['body/AssignedTo/Email']))
```

## Help in the designer

The new designer includes Copilot, and with Copilot access the expression assistant (preview) can create, update and fix expressions. Treat its output like any other draft: read it and test it.
