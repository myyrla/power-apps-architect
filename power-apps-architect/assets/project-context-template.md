# [Project name]: project context

Keep this file updated and give it to the agent at the start of each session. It is the source of truth; split it into separate files (REQUIREMENTS.md, ARCHITECTURE.md, DATA_MODEL.md, SCREEN_MAP.md, DESIGN_SYSTEM.md, APP_STATE.md, DECISIONS.md) when it grows.

**Before sharing it:** this file describes structure, never data. Do not put real records, people, e-mails, tenant or environment IDs, internal URLs, secrets or tokens here. For confidential list, table, column, connection or flow names, use fictitious aliases and keep the real mapping in a separate private file that you never send to the agent. Check your organization's policy on sharing internal systems with AI tools.

## Private alias map (keep this table OUT of what you send)

| Alias used with the agent | Real name | Kind |
|---|---|---|
| Requests | ... | SharePoint list |
| AuditLog | ... | SharePoint list |

## Overview

- Objective:
- Users and profiles:
- Maturity: prototype / PoC / MVP / staging / production
- Locale of the Studio: (for example pt-BR, en-US)
- Target devices and breakpoints:

## Data sources

| Source | Type | Table or list | Column (internal name) | Type | Required | Notes |
|---|---|---|---|---|---|---|

## Business rules

| ID | Rule | Status (confirmed / proposed) | Origin |
|---|---|---|---|

## Screens

| ID | Technical name | Purpose | Profiles | Navigates to |
|---|---|---|---|---|

## Global state

| Name | Kind (var, col, nf) | Type | Purpose | Set by | Used by |
|---|---|---|---|---|---|

## Design tokens

Colours, typography, spacing, radii, control heights.

## Components

| Name | Inputs | Outputs | Used by |
|---|---|---|---|

## Confirmed control catalog for this tenant

| Control@version | Sample source | Date | Status (PASTE_CONFIRMED...) |
|---|---|---|---|

## Decisions

| ADR | Decision | Status |
|---|---|---|

## Open questions and pending items

- 
