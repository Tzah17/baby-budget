# Baby Hub — Project Guide

## Product
Shared Hebrew RTL, mobile-first app for a couple preparing for a baby. V2 expands the original Baby Budget into a hub with six areas: Home, Budget, Preparations, Hospital Bag, Pregnancy Checks and Safety.

## Stack
- Repository: Tzah17/baby-budget
- GitHub Pages from main; main app is index.html.
- Plain HTML/CSS/JavaScript; keep it lightweight.
- Supabase project xewoeopijjgaaqqcyqnp: email/password Auth, Postgres and Realtime.
- Never use or commit database passwords/service-role secrets. The browser publishable key is intentionally public.

## Tables
### baby_budget_items
Existing source for budget, preparation tasks and packing. Important fields: id, item, category, min_price, max_price, slider, actual_price, enabled, purchased, gift, type (product/task/packing), completed, needs_purchase, archived.

### pregnancy_checks
V2 pregnancy-check tracker imported from the workbook's בדיקות tab: trimester, test_name, week_text, date_window, test_date_text, completed, notes.

### safety_notes
Read-only safety cards imported from the workbook's הערות בטיחות tab: topic, important, impact, source_url.

### prep_items
V2 staging/extension table created for richer workbook metadata. Do not depend on it for current UI until its richer MASTER import is completed; current preparation/packing UI intentionally uses baby_budget_items to preserve all existing user state.

## Current V2 navigation
- ראשי: combined progress and next unchecked pregnancy item.
- תקציב: existing budget behavior.
- הכנות: task/checklist view.
- תיק לידה: packing view.
- בדיקות: trimester-based checklist imported from workbook.
- בטיחות: safety notes with their source links.

## Budget rules
- actual_price overrides slider when non-null.
- Slider 0%=min, 100%=max; slider changes only on change/release and clears actual_price.
- Gifts contribute zero.
- Planned totals include enabled, non-archived, non-task rows with needs_purchase=true.
- Spent is purchased price history.
- Task/packing completion is independent of purchase state.

## Critical iPhone rule
Never render or write to Supabase continuously during range input dragging. Slider commits only on change/release. Avoid expensive full-list work on touchmove/input. This previously caused Safari instability.

## Realtime
baby_budget_items and pregnancy_checks are in supabase_realtime. The UI listens for INSERT and UPDATE on baby_budget_items and UPDATE on pregnancy_checks. Item updates and inserts merge into the local list by ID, including archived rows for expense history. Safety notes are read-only.

## Source workbook
The V2 concept and pregnancy/safety content came from the uploaded birth checklist workbook. Preserve source wording rather than silently changing medical/safety guidance. The workbook also contains richer MASTER metadata (priority, quantity, when needed, notes, shopping links) that can be imported in a later iteration.

## Collaboration
Before editing, fetch latest main and read this file + index.html. Both partners may edit via separate ChatGPT sessions. Never overwrite a newer main revision; re-fetch/reconcile. Keep changes focused, preserve RTL/Auth/Realtime/mobile performance, and update this guide when architecture changes.

## V2 status — 2026-10-01
- Supabase migration baby_hub_v2_core applied.
- pregnancy_checks and safety_notes seeded from the workbook.
- prep_items created and initialized as a safe extension path.
- Existing baby_budget_items preserved; no destructive migration.
- GitHub V2 frontend committed to main.

## Manage list items — 2026-11-07
- Add, edit and remove items in Budget, Preparations and Hospital Bag. The editor is outside the rendered list so Realtime updates do not discard an open form.
- Use server-generated item IDs: omit id in new inserts. The Supabase migration baby_budget_items_generated_id initializes the identity sequence above the existing IDs; see database/item-identity.sql for the applied SQL.
- Edit name, category, type, needs_purchase and unpurchased price bounds. Purchased prices remain editable in the existing inline price field. Only changed fields are sent on edit.
- Removal archives the row after confirmation. Archived items are hidden from lists and planned totals; any recorded expense still contributes to spent. No item is physically deleted by this UI.

## Weekly checklist — 2026-11-18
- New tab "📅 לפי שבוע" for an initially empty, user-authored pregnancy-week checklist.
- Add task with title and week (1–42); tasks group in ascending week order; each has independent completed checkbox and delete confirmation.
- Table public.weekly_tasks (id identity, week, title, completed, created_at). Migration add_weekly_tasks_checklist applied.
- RLS permits only the two existing partner auth user IDs for select/insert/update/delete; authenticated API grants; table added to supabase_realtime.
- UI subscribes to INSERT/UPDATE/DELETE and updates the shared in-memory list. No preloaded tasks.

## Weekly dates and Google Calendar — 2026-11-18
- User-specified anchor: week 30 starts 2026-11-19. Week n starts 7*(n-30) days from that date; show start/end dates and preview on week input.
- Each task opens a prefilled Google Calendar all-day event on the first day of its week using a Calendar template URL. This opens a draft; Google does not provide a callback confirming save.
- User explicitly confirms calendar addition with "הוספתי ליומן". Only then set weekly_tasks.calendar_added=true; allow unmarking. State syncs via existing weekly_tasks Realtime UPDATE.
- Migration weekly_tasks_calendar_tracking adds calendar_added boolean default false. No Google account permissions or tokens stored.

## Purchase timing — 2026-11-20
- Added nullable text column `baby_budget_items.purchase_timing` with values `before_birth`, `first_days`, `months_1_3`, `months_3_6`, `months_6_plus`, `as_needed`. A database CHECK constraint limits values.
- Seeded the 100 currently active product rows with suggested timing based on product type; all timing suggestions are editable, not medical mandates. Tasks/packing checklist rows retain null timing.
- Budget page displays timing chips and a timing filter; item editor exposes purchase timing for products. Item updates sync through existing Realtime.
- Existing prices, purchased status, gifts, completed status and expense calculations are unchanged.

## Baby hospital bag — 2026-12-03
- Added dedicated תיק לתינוק tab and home progress card using existing packing rows with category תיק לתינוק. Hospital Bag excludes this category; new baby bag items default to packing and no purchase required.
- Seeded ten checklist entries from the user-provided image, excluding partner items. Existing Realtime, editor and archive behavior are reused; seeded items have no budget impact.

## Packing purchase status — 2026-12-03
- Both bag tabs derive purchase status at render time from existing budget rows using explicit packing-ID to budget-ID links (including composite clothing entries and shared postpartum underwear). Existing realtime updates refresh these statuses. TENS uses its own budget-enabled packing row.
- Purchase status filter distinguishes missing, owned, check and pack. Unmatched household items are marked to check at home; colostrum collectors are unmatched, and Haakaa is an approximate match for milk catcher. No financial or packing-completion fields changed. New packing entries are not automatically linked; explicit mappings need maintenance.
