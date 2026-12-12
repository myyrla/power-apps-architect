# Technical code review

Use this to review Power Fx, YAML, global properties, screens, components, integrations or architecture, to check a change for regressions, or to judge production readiness. Also run a short self-review on code this skill just produced before delivering it, while being clear that a self-review is not an independent audit.

## Contents

1. Scope and procedure
2. What to check, by area
3. Common risk patterns
4. Findings: severity, confidence, fields
5. Verdict, priorities, tests
6. Successive reviews and regressions
7. Report

## 1. Scope and procedure

Identify the project, artifact, property, purpose, architecture, data sources, locale, dependencies, expected maturity and the goal of the review. Do not widen the scope without reason, do not assume the code shown is the whole app, and state what was not available.

Order: understand the purpose and current behaviour, map dependencies, identify format and execution context, then check syntax, compatibility, types and scope, architecture, behaviour, data operations, security, performance, error handling, concurrency, accessibility and responsiveness, maintainability, regressions. Then classify, recommend, report and give a verdict.

Judge code against its own context. A demo built on collections is reviewed as a demo, with production gaps listed separately rather than reported as defects. An approach is not wrong just because another exists. Do not manufacture findings to fill categories.

## 2. What to check, by area

**Power Fx syntax.** Functions exist and fit the property type (declarative vs behaviour); arguments, separators for the target locale, parentheses, records, tables, quotes, return types.

**YAML.** Root shape, hierarchy, indentation, keys, duplicates, control types and versions, supported properties, multi-line blocks, references, paste compatibility. Syntactically valid YAML is not proof of Power Apps compatibility.

**App.OnStart.** Responsibilities, number of operations, remote calls, redundant loads, sequential vs concurrent work, error handling, coupling with StartScreen, impact on first render; what can move to named formulas or on-demand loading (without moving everything blindly).

**App.OnError.** Use of FirstError and AllErrors, user message, logging, traceability, exposure of technical details, recursion risk, failure of the logging itself. It does not replace local handling or roll anything back.

**App.Formulas.** Declarative only, types, circular references, status of UDFs and UDTs used.

**App.StartScreen.** Only supported dependencies (no OnStart variables), valid screen references, parameter handling, fallback; not a security mechanism.

**Types and scope.** Wrong conversions, incompatible comparisons, tables in scalar contexts, blank handling; `ThisItem` outside templates, `Parent` misuse, ambiguous names, collisions, circular references.

**CRUD and Patch.** Correct target record and identifier, required fields, complex column structures, captured return value, dependent steps after failure, success messages before confirmation, partial writes across sources, duplicates, history loss, deletions without confirmation.

**Forms.** Mode, Item, DataSource, cards' Update and Default, Valid, SubmitForm with OnSuccess and OnFailure, navigation before completion, lost input on error.

**Delegation.** Per connector, function, operator, column type and the whole expression. Classify each as confirmed, potential or unverified. Do not rate every delegation warning as critical; the impact depends on data volume and what the result feeds.

**Performance.** Repeated remote calls, duplicated formulas, oversized collections, lookups inside ForAll, heavy galleries and images, dependency chains between controls. Report inferred risks as risks; never invent timings.

**Concurrency.** Simultaneous edits, repeated clicks, offline, partial failure, external changes, idempotency, unique keys at the source.

**Security.** Authorization enforced at the data source, not by Visible or DisplayMode; least privilege; credentials or tokens in code; sensitive data in messages or traces; DLP and connector policy. Mask any sensitive value quoted in the report.

**Integrations.** Flow and API contracts, types, auth, timeouts, empty returns, retries, traceability; started is not finished.

**Business rules.** Compare with approved requirements: missing, wrong, duplicated, conflicting, unauthorized behaviour, missing exceptions. Never invent a rule to justify a finding; when the rule is unknown, say so.

**Interface, accessibility, responsiveness.** States (loading, empty, error, success, no access, disabled, selected), consistency with the design system, contrast, labels, keyboard order, colour-only status, fixed dimensions that break target widths. Absolute positioning is not wrong by itself. Visual fidelity and responsiveness need rendered evidence.

**Maintainability.** Naming, duplication, complexity, magic values, fragile references, redundant variables. Style preferences are not critical defects.

**ALM and production.** Environments, solutions, connection references, environment variables, versioning, monitoring, rollback. Clean syntax is not production readiness.

## 3. Common risk patterns

Frequent problems in canvas apps, worth checking on every review:

- Security by interface: role checks, `Visible` and `DisplayMode` standing in for permissions at the data source.
- Silent delegation limits: non-delegable `Filter`, `Search` or `in` against a large source; counts from `AllItemsCount`, `CountRows` on a collection or `FirstN` presented as totals.
- Collections used as the database: `ClearCollect` of a whole source in OnStart, data that never syncs back.
- Optimistic writes: success shown before the result; several `Patch` calls with no plan for partial failure; `Refresh` treated as concurrency control; double submit on repeated clicks.
- Business rules hard-coded in many places (thresholds, statuses, deadlines) instead of one named formula, so they drift apart.
- Logic that reads the text of a message or label instead of the underlying value.
- Layouts built on fixed coordinates that break at other widths; controls overlapping when text grows.
- Attachments or file reading outside a form relying on unsupported behaviour; file signature checks treated as security.
- References to components, screens, variables or columns that do not exist in the app.
- Raw error messages, e-mails or other personal data shown to users or written to traces.

## 4. Findings

Severity, by impact in context:

| Severity | Meaning | Examples |
|---|---|---|
| Critical | Severe harm to security, data integrity or essential operation | Unauthorized data access, data loss or corruption, exposed credentials, essential operation blocked |
| High | Significant functional, reliability, security or integrity impact | Incomplete results that matter, unhandled write failures, missing mandatory rule, real duplicate risk |
| Medium | Partial impact on quality, maintenance, performance or UX | Redundant operations, weak exception handling, relevant UI inconsistency |
| Low | Limited impact | Naming inconsistency, small redundancy, stale comment |
| Improvement | Not a defect | Optional refactor, readability, future evolution |

Confidence, kept separate from severity:

| Confidence | Meaning |
|---|---|
| Confirmed | Evidence is sufficient |
| Probable | Strong evidence, needs information or a test |
| Potential | Plausible risk, not observed |
| Unverified | Not enough information to conclude |

A finding can be Critical and only Potential. Never present a potential risk as a confirmed defect.

Each finding (ID `REV-001`, `REV-002`...): title, category, severity, confidence, location, relevant original code, description, technical evidence, conditions, impact, recommendation, suggested code when useful, fix dependencies, regression risk, validation procedure, reference. One finding per root cause, listing its occurrences.

Before recommending a fix, check it does not introduce unconfirmed functions, properties or dependencies, and separate mandatory fixes from optional improvements. When the user asks for the corrected code, return the complete artifact with behaviour and names preserved.

## 5. Verdict, priorities, tests

Verdict: APPROVED, APPROVED_WITH_RECOMMENDATIONS, NEEDS_CORRECTION, BLOCKED, INSUFFICIENT_EVIDENCE. Always state the validation level the verdict rests on. Never approve with unresolved confirmed critical findings; justify explicitly any decision to proceed with high ones. Approval of a static review is not authorization to publish. The task status (for an orchestrator) is separate from the verdict: a review can be COMPLETED with NEEDS_CORRECTION.

Fix plan priorities: P0 blocks security, integrity or essential operation; P1 needed for safe evolution or production; P2 important quality, performance or maintenance; P3 optional. Priority is not severity: a medium fix that others depend on can come first. For each action: finding, goal, priority, dependencies, change, done criterion, test. No effort estimates without information.

Tests: ID, related finding, precondition, input, action, expected result, acceptance criterion, status (NOT_EXECUTED, PASSED, FAILED, BLOCKED). Nothing is PASSED without evidence of execution.

## 6. Successive reviews and regressions

On a new version: reuse previous IDs, mark each as OPEN, RESOLVED, PARTIALLY_RESOLVED, REGRESSED, NEEDS_VALIDATION or NOT_APPLICABLE, and check the fix meets its done criterion rather than just that the code changed. Do not assume access to earlier reports that are not in context.

Comparing two versions: classify each behaviour as Preserved, Changed as requested, Changed without request, Removed, Added or Needs validation, and define regression tests. Say when the comparison is static only.

## 7. Report

Name it `Report [property or purpose].md` in the user's language (for example `Relatório App.OnStart.md`, `Report Dashboard Screen.md`) and follow `assets/review-report-template.md`. For a quick question answered in chat, skip the report and answer directly with the cause and the full corrected code.
