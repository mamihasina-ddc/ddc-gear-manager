# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

DDC Gear Manager is a **single-file web application** (`index.html`) — no build system, no package manager, no framework. The entire app is vanilla HTML, CSS, and JavaScript, backed by Supabase (auth + database + storage).

## Running the App

Open `index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

There are no build steps, no `npm install`, no compilation. The only dependency is the Supabase JS SDK loaded via CDN (`cdn.jsdelivr.net`).

## Architecture

### Single-file structure

All code lives in `index.html`:
- **Lines 1–150**: CSS and custom properties (DDC brand colors, component styles)
- **Lines 153–300**: HTML structure — auth box, five page panels, single shared modal overlay
- **Lines 301–1401**: `<script>` block containing all application logic

### Supabase connection

Credentials are hardcoded at the top of the script block (`SUPABASE_URL`, `SUPABASE_ANON_KEY`). This is intentional — Supabase anon/publishable keys are safe for client-side use; row-level security on the Supabase side controls access.

### State management

All data is held in module-level arrays loaded once on boot and after every mutation:

```
me, profiles[], gear[], projects[], bookings[], auditRows[]
```

`loadAll()` fetches all five tables in parallel via `Promise.all`. Every write operation calls `loadAll()` then re-renders the current page.

### Page navigation

Five pages (`gear`, `projects`, `tracking`, `audit`, `team`) are rendered as sibling `<div>` elements. `showPage(name)` toggles the `.hidden` class to show only one at a time, then calls the corresponding `render*()` function.

### Modal pattern

A single shared modal overlay (`#modalOverlay → #modal → #modalBody`) is reused for all dialogs. `openModal(title, subtitle, html)` injects arbitrary HTML into `#modalBody`. Inline `onclick` attributes in the injected HTML reference global functions.

### Database schema (Supabase tables)

| Table | Key columns |
|---|---|
| `profiles` | `id` (= auth user id), `full_name`, `role` |
| `gear` | `name`, `serial_number`, `location`, `storage`, `condition`, `condition_note`, `status` (in_store/checked_out/decommissioned), `current_project_id`, `last_user_id`, `image_url`, `archived` |
| `projects` | `name`, `client`, `status` (planning/scheduled/active/past), `destination`, `leader_id`, `team_member_ids` (uuid[]), `affected_gear_ids` (uuid[]), `field_start`, `field_end` |
| `bookings` | `gear_id`, `project_id`, `status` (not "returned" = active) |
| `audit_log` | `action`, `actor`, `verifier`, `gear_id`, `project_id`, `booking_id`, `note` (JSON string) |

The SQL required to add columns that may not exist yet is documented in an HTML comment at the bottom of `index.html` (lines ~1404–1434).

### Gear movements (checkout / transfer / return)

Movements are the core workflow:
1. Individual: `openMovementModal(gearId, type)` → `commitMovement(gearId, type)`
2. Batch: `batchCheckout(projectId)` / `batchReturn(projectId)` on selected gear within a project modal

Checkout and return call Supabase RPCs (`rpc_checkout_gear_now`, `rpc_return_booking`) and then directly update the `gear` table snapshot fields (`status`, `location`, `current_project_id`). Transfer only updates `gear.location` (no booking change). All three write an `audit_log` row with a JSON `noteObj` containing recipient, verifier, locations, date, and project.

### Photo uploads

`uploadGearPhoto(file)` uploads to the Supabase Storage bucket `gear-photos` (must be created with Public access). Path: `{userId}/{timestamp}.{ext}`. Returns a public URL stored in `gear.image_url`.

### Security helpers

`escapeHtml(s)` and `escapeAttr(s)` are used consistently when inserting user data into innerHTML. All user-supplied values must go through these before being placed in HTML strings.

## Key Conventions

- **No innerHTML without escaping**: user-controlled values always go through `escapeHtml()` / `escapeAttr()` before insertion into innerHTML.
- **Gear location is locked in the Edit modal** — location and `last_user_id` can only change through a Movement (checkout/transfer/return), not through the general Edit form.
- **"planning" status is coerced to "scheduled"** when saving projects (both `createProject` and `saveProject`).
- **Batch return auto-marks the project as "past"** after completion.
- **Archive is soft delete**: sets `archived: true` and `status: "decommissioned"`; items remain in the DB and appear when "Show archived" is checked.
- **Audit log `note` field is a JSON string**, not a native JSON column. Parse with `JSON.parse(a.note)` when reading.
