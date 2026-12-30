---
name: angular-data-layer
description: Typed HTTP integration, interceptor error handling, DTO mapping, and PrimeNG/Material enterprise tables with server paging/filter/sort.
---

# Angular Data Layer & Enterprise Tables — Mohamed's playbook

Most of my screens are: filter bar + server-paged table + row actions + details/edit drawer or page. This skill is that screen, done right.

**Tiers:** T1 wire endpoint/table following existing pattern · T2 new API surface (contract confirmed first; never invent backend fields).

## Ownership
- Components never build URLs. Feature data-access service owns endpoints, DTOs, and mapping to view models.
- DTO ≠ view model when shapes differ (status enums → localized label keys, dates → display format, nested coverage → flat rows). Map at the boundary, type both sides.

## Error handling — one owner per error class
| Class | Owner | Behavior |
|---|---|---|
| 401/403 auth | interceptor | session handling / redirect, no toast spam |
| 422 validation | form layer | field mapping (forms skill), no generic toast |
| 5xx / network | interceptor | one localized toast, deduplicated |
| Business rule (409 etc.) | feature code | specific localized message |
Double notification (interceptor toast + component toast) is a defect. Retry only idempotent GETs, with backoff, and only where the project already does.

## Server-driven table contract
```ts
interface TableQuery { page: number; pageSize: number; sortField?: string; sortDir?: 'asc'|'desc'; filters: Record<string, string | number | null>; }
interface PagedResult<T> { items: T[]; total: number; }
```
- One typed query object drives one request per state change; text filters debounced (~300ms); `switchMap` cancels stale requests so slow earlier responses cannot overwrite newer ones.
- Server returns `total` with the page. Client-side paging over a full fetch is only for genuinely small, bounded lists — and is labeled as such.
- Loading state on the table (skeleton/spinner per library), empty state with a clear action, error state with retry — three distinct states, never a blank grid.
- Column config is data (field, header key, sortable, width, format), header labels are translation keys, dates/numbers/currency locale-formatted, RTL column order verified.
- Row actions permission-gated to match backend rules; destructive actions confirm with the record's identity in the message.
- Export (Excel/CSV) goes through the backend or a declared client exporter with the current filter state — never exports only the visible page while implying all results.
- Query state in URL when the existing app pattern does (shareable filtered views).

## Realtime lists (POS/KDS, call center)
One socket owner in core/feature service; events merge into signal state by id (upsert/remove), reconnect with backoff, visible stale/disconnected indicator, no duplicate rows after reconnect (dedupe by id + version/timestamp).

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings, Arabic+English keys added together, no unapproved dependency.
