---
name: offline-erp-apps
description: Build, extend, debug, and speed up offline single-file HTML business applications (ERP-style tools, registers, trackers, comparative-statement/work-order systems) that persist data to Excel files on a shared drive with no server or cloud. Use this skill whenever the user wants an offline HTML app, a single-file tool backed by Excel/xlsx data, wants to add features to an existing large single-file HTML app without breaking it, needs to merge real Excel/ERP exports into an app's embedded database, or complains that such an app "hangs", "is slow", or "stops working after clicking around". Also use it for questions about embedding large datasets in HTML, multi-user file locking on shared drives, or Excel round-trip persistence from the browser.
---

# Offline single-file HTML ERP apps

A methodology for business apps delivered as **one HTML file**: all code, data, and libraries embedded; data persisted to `.xlsx` on a shared drive; no server, no cloud, works from `file://` in Chrome/Edge. Battle-tested on a procurement ERP with ~12k price records, ~4k work orders, and a 4.6 MB final file.

## When you're in this domain

The constraints that define everything else:
- **The file IS the app and the deployment.** Users copy it, double-click it, email it. Never split into multiple files unless the user asks.
- **Excel is the database.** A `.xlsx` is a ZIP — it physically cannot be patched incrementally; every save rewrites the whole file. Design around that (see performance reference).
- **Chrome/Edge only for folder auto-connect.** `showDirectoryPicker` (File System Access API) does not exist in Firefox. In Firefox, fall back to a one-click "open file" + "Save downloads the file" flow.
- **Real business data, real formats.** Parse the user's actual documents; never invent generic placeholder schemas.

## Core workflow

1. **Read before touching.** For an existing app, extract the JS (`<script>` blocks) to a scratch file and map: view routing (how nav switches views), state object shape, save/load path, and which identifiers are `function` declarations vs `let`/`const` (this distinction decides everything — see below).
2. **Never edit a large existing app inline.** Build a **patcher script** (Python) that takes the pristine original and applies: byte-spliced data blob, exact-match text replacements (assert each match count!), and appended extension `<script>`/`<style>` blocks. Re-runnable, reviewable, and one bad edit never corrupts the master. See `references/extension-pattern.md`.
3. **Extend by wrapping, not rewriting.** New features live in an appended extension module that wraps the app's global functions. Read `references/extension-pattern.md` for the technique and its three famous traps (scope, boot order, routing).
4. **Data work is a pipeline, not an edit.** Rebuilding or merging data from Excel sources follows `references/data-pipeline.md`: header-based parsing, canonicalization, dedup with human-review pairs, and an explicit authoritative-source policy.
5. **Test the real file in jsdom — with real clicks.** Every build gets booted headlessly and driven like a user. `references/testing.md` has the harness template and the click-testing rule that catches bugs programmatic tests cannot.
6. **Profile before optimizing.** When "it's slow", never guess. `references/performance.md` has the profiling harness and the ranked list of killers actually found in production.

## Non-negotiable principles

- **Parse by header, not position.** Column mapping from any Excel/PDF source keys off header names, robust to layout drift.
- **Assert every text replacement.** `str.replace` silently no-ops on a missing anchor; a patcher must count matches and fail loudly. Silent no-ops caused two real shipped bugs.
- **Keep all price/history records forever.** Corrections supersede (with a log entry), never delete. The audit trail is the product.
- **Manual save like Excel beats autosave.** Full-workbook saves are seconds of frozen UI; tie them to Ctrl+S / a Save button, a visible "● Unsaved / ✓ Saved" chip, a `beforeunload` guard, and a gentle periodic reminder. Never save-per-keystroke.
- **Compress embedded data.** Large JSON embedded raw makes the browser parse megabytes of text at every launch. Deflate + base64 + inline pako inflate cut 9.2 MB → 755 KB with ~0.3 s decompress. Template in `references/extension-pattern.md`.
- **Documents print on paper.** Print previews stay white even in dark themes; `@media print` resets all theme variables to the clean default palette.
- **Deliverables are versioned.** Every build ships as `AppName_vN.html` alongside the raw data snapshot (JSON) and a styled audit workbook listing every correction, merge, and review item. Tell the user to archive them.

## Reference files

| File | Read when |
|---|---|
| `references/extension-pattern.md` | Modifying/extending an existing single-file app; embedding or compressing data; the scope/boot/routing traps |
| `references/data-pipeline.md` | Extracting from Excel/PDF sources; merging ERP exports; canonicalization and dedup; merge-conflict policy |
| `references/performance.md` | Anything slow or hanging; save architecture; render caps and lazy sections |
| `references/testing.md` | Setting up the jsdom harness; writing click-based navigation tests; baseline discipline |
