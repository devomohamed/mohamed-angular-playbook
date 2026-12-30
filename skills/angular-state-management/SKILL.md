---
name: angular-state-management
description: Signals + RxJS state ownership and subscription hygiene. No new NgRx. Guards Mohamed's most repeated drift.
---

# State Management — Mohamed's playbook

**Stance (hard):** signals + RxJS + feature facades. **No new NgRx/NGXS/Akita.** Existing store in a project: preserve, don't expand without discussion. No React patterns imported into Angular code.

## Ownership table
| State | Owner |
|---|---|
| Screen-local UI (tabs, filters, selection, dialog open) | component signals |
| Feature data (list, details, loading/error) | feature facade/service with signals, fed by RxJS HTTP |
| Async streams, search-as-you-type, sockets | RxJS, converted to signal at the boundary (`toSignal`) |
| App-wide (session, locale, theme, permissions) | core service with signals |
| Server cache | the data layer; do not mirror server data into a second hand-synced store |

## Subscription hygiene — the patterns, in preference order
1. **Template/signal consumption** (no manual subscribe):
   ```ts
   readonly customers = toSignal(this.service.customers$, { initialValue: [] });
   ```
2. **`takeUntilDestroyed`** when subscribing in code:
   ```ts
   private readonly destroyRef = inject(DestroyRef);
   ngOnInit(): void {
     this.filters.valueChanges
       .pipe(debounceTime(300), distinctUntilChanged(), switchMap(f => this.service.search(f)), takeUntilDestroyed(this.destroyRef))
       .subscribe(result => this.rows.set(result.items));
   }
   ```
3. Explicit `Subscription` + `ngOnDestroy` only on Angular versions without `takeUntilDestroyed` — say why in the handoff.

**Banned:** bare `.subscribe()`; nested subscribes (compose: `switchMap`/`combineLatest`/`forkJoin`/`withLatestFrom`); data-loading in constructors (use `ngOnInit`/resolver/signal pattern); subscribing just to set a field the template could consume; `subscribe` in a loop.

## Signal discipline
- Source state writable in one place; everything else `computed`. No duplicated derived copies.
- `effect()` for side effects only (logging, persistence, DOM), never to synchronize two pieces of state that `computed` can derive.
- Updates are immutable replacements (`signal.update(list => [...list, item])`), not in-place mutation.
- Loading/error/empty are explicit fields of the feature state, reset rules defined (on route leave, on filter change, on logout).

## Realtime state
Socket events upsert by id into signal collections; ordering by server timestamp; reconnect refetches a snapshot then resumes events (no gap, no duplicates); stale indicator when disconnected.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings, Arabic+English keys added together, no unapproved dependency.

- Grep diff for `.subscribe(`: each occurrence has teardown or is removed.
