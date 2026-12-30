# Domain patterns (anonymized)

Reusable screen/state patterns from the product domains I work in. Patterns only — no company names, no employer code, no client data. Status names are generic examples; always confirm the real enum and transition rules from the project's API contract before coding.

## Insurance platform
**Policy lifecycle:** `draft → issued → active → (endorsement) → renewed | expired | cancelled`. Screens: policy list (server table, status filter), policy details (coverage, beneficiaries, documents), enrollment wizard (personal data → plan/coverage → beneficiaries → review → issue), renewal flow reusing enrollment with prefilled data.
**Claim lifecycle:** `submitted → under-review → (needs-info ⇄ submitted) → approved | partially-approved | rejected → settled`. Patterns: claim submission form with document uploads; reviewer queue with assignment; approval actions permission-gated by amount/role; every transition writes an audit entry (who, when, from→to, note) shown as a timeline; eligibility check before submission (coverage active? limit remaining? exclusion applies?) with the rule result explained in UI, not just pass/fail.
**Coverage model:** limits, consumed, remaining; co-payment percentage vs fixed; exclusions list; beneficiary relationships. Money values: currency-aware formatting, never float arithmetic in UI for totals the backend owns.
**UI patterns:** status chips with localized labels mapped from codes; amount-threshold approval routing; document preview with type/size validation; beneficiary `FormArray` with relationship rules.

## Point of sale / kitchen display
**Order lifecycle:** `new → accepted → preparing → ready → served/completed | cancelled`. Roles see different queues: dispatcher (assignment), order taker (entry), cashier/POS (payment), call center (phone orders), kitchen display (preparation queue, large-touch, high-contrast, minimal interaction).
**Realtime:** socket events upsert orders by id; queue ordering by priority + age; aging indicators (color escalation by wait time); disconnected state is loud, with snapshot refetch on reconnect. Sound/visual alert on new order where the role needs it, respecting browser autoplay limits.
**Entry patterns:** product grid + modifiers, cart with quantities/notes, offline tolerance expectations clarified with backend (queue-and-sync vs hard block) — never assumed.

## Telecom / call center
**Campaign lifecycle:** `draft → scheduled → running → paused → completed`; audience segments, scripts, outcome codes per call.
**Call states:** `idle → ringing → connected → on-hold → wrap-up → idle`; agent status is app-wide state (core service), call timer, disposition form required before next call. VoIP/SIP integration sits behind a service boundary; UI never talks to the telephony layer directly.
**Patterns:** live agent board (realtime), campaign results table with server paging, plan selection + onboarding wizard, usage/billing summary cards.

## Store-builder e-commerce
**Catalog/PIM:** product list with bulk actions, product editor (variants, attributes, media), category tree, offline/online product states, import/export with progress and error report.
**Storefront:** cart state (guest vs account merge on login), checkout steps (address → delivery → payment → review), order tracking timeline, delivery workflow states.
**Patterns:** media upload with ordering, variant matrix generation, price/stock per variant, store settings forms with live preview where the product supports it.

## Cross-domain patterns
- **Audit timeline** on every entity with a lifecycle: transitions are data, rendered the same way everywhere.
- **Permission-gated actions** matched to backend rules; hidden vs disabled chosen deliberately (disabled + reason tooltip when the user can request access).
- **Status code → localized label + color** mapping in one place per feature; unknown codes render as the raw code, never crash.
- **Server tables everywhere:** filter bar + paged grid + row actions + details drawer/page (data-layer skill).
- **Forms with server validation** and Arabic messages (forms + localization skills).
