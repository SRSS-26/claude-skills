# Performance playbook: "the app is slow / hangs"

Rule zero: **profile before fixing.** Guessing produced three plausible-but-wrong fixes before measurement found the real killers in minutes. jsdom timings are ~4–6× slower than Chromium but *relative* costs are faithful.

## Profiling harness

```js
// after booting the real file in jsdom (see testing.md):
for (const v of views){
  let t0=Date.now(); w.go(v); const first=Date.now()-t0;
  w.go(other); t0=Date.now(); w.go(v); const repeat=Date.now()-t0;
  console.log(v, first, repeat);
}
```

One view being 5× the others is your target. Repeat-visit cost isolates caching effects.

## The killers actually found (check these first, in order)

1. **Full-database save on every edit.** `changed(){ setTimeout(saveDB, 700) }` — every keystroke scheduled a complete multi-MB Excel rebuild+write. Symptom: *starts fast, degrades while working*. Fix: **manual save like Excel** — `changed()` only sets a dirty flag; Ctrl+S / Save button does the real work; "● Unsaved / ✓ Saved" chip; `beforeunload` guard; gentle reminder toast every few minutes while dirty. Users prefer this to any autosave.
2. **Double workbook build per save.** The save path built the main DB *and* a per-cell-styled backup + checksum every time. Styled workbooks over 10k+ rows cost multiples of plain ones. Fix: heavy styled backup only on manual save; if any background save exists, it writes only the plain DB.
3. **Unbounded table renders.** A view rendering thousands of item rows (or a pivot over all items × suppliers). Fix: first paint ≤150–300 rows + "Show more (+N)" button; cap pivots with a "narrow your filter" hint; skip per-row stats entirely on the no-filter fast path.
4. **Eager rendering of collapsed content.** Hundreds of "completed" rows inside a closed `<details>` still cost full HTML parse. Fix: lazy-build the tbody on first `toggle` open. (This took a 330 ms view to 61 ms.)
5. **Per-keystroke recomputation of injected panels.** Editors that re-render on change rebuild extension banners each key. Fix: signature-cache the banner HTML (unit + item list) and reuse.
6. **Memoize dashboards** by a cheap data signature (collection lengths + today) — recompute only when the signature changes; re-append cached HTML otherwise. Only safe for views whose HTML uses `onclick` attributes (no `addEventListener` bindings lost on re-insert).

## What is *not* usually the problem

- Indexed lookups (a prebuilt Map over 12k records is microseconds per hit — verify the index exists before blaming it).
- Datalists with a few thousand options (Chromium copes).
- One-time boot parse *after* data compression (see extension-pattern.md).

## Save-time UX

`XLSX.write` is synchronous — a big save blocks the UI for seconds and *looks like a hang*. Always show a blocking overlay ("Saving database… large file, please wait") with a spinner, `await` a ~60 ms timeout first so the overlay paints, then run the write. Never show the overlay for background saves.

## Incremental saves: the honest answer

`.xlsx` is a ZIP — no incremental writes exist. A journal/replay sidecar is the only true delta design and is a corruption-prone redesign in multi-user shared-drive setups; do not offer it lightly. The practical equivalent: manual-save-only + split light/heavy save paths above.

## Housekeeping that helps

- Delete dead embedded weight the user approves (scanned letterhead images, unused libraries).
- A dedicated Edge app window (`msedge --app="file:///…"` in a `.bat` beside the HTML) gives a chromeless, extension-free environment; recommend clearing history but **keeping site data** or logins/theme reset each session.
