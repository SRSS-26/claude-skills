# Extension pattern for single-file HTML apps

How to add major features to a large existing single-file app **without rewriting it**: append an extension `<script>` after the main script and wrap the app's own functions. Plus the data-embedding/compression recipe.

## Why wrapping works — and exactly when it doesn't

In a classic (non-module) `<script>`, **top-level `function` declarations become properties of `window`**, and every call site resolves them through the global object *at call time*. So this pattern upgrades any behavior:

```js
const _saveCS = window.saveCS;
window.saveCS = function(...args){
  _saveCS.apply(this, args);      // original behavior
  /* new behavior here */
};
```

Even `onclick="saveCS()"` attributes pick up the wrapper. Chain multiple extension files freely — each wraps the previous.

### Trap 1 — `let`/`const` are invisible to extensions
Top-level `let state = {...}` and `const CONFIG = [...]` create *script-scope lexical bindings*, **not** window properties. An extension referencing them gets `ReferenceError`/`undefined`. Fixes, in order of preference:
1. Patcher text-edit `let`→`var` / `const`→`var` for the few globals the extension truly needs (identical semantics at top level, now reachable).
2. Keep a private copy in the extension (for constant lists).
3. Read the value from the DOM instead (for transient editor state — e.g., collect item names from the editor's inputs rather than the closure's `curCS`).

Audit every identifier your extension touches against the original declarations **before** writing code.

### Trap 2 — boot has already run
The main script's boot IIFE (seed data, first render) executes during parse, *before* the extension loads. Wrapping `seedData()` only affects **future** calls. The extension's own boot must therefore also apply its seeding/adjustments **post-hoc** to the already-built state, idempotently:

```js
function ensureExt(){ if(!S.myNewKey) S.myNewKey = seedFromAPPDATA(); }
// call at extension load AND inside the seed/parse wrappers
```

Guard adoption of richer data so user edits are never clobbered: only replace app state from embedded data when the loaded state clearly lacks the new fields.

### Trap 3 — never route by your own flags (the freeze bug)
If the extension adds views, do **not** track "current view" in an extension variable. The original app's nav handlers may switch views internally *without calling* `go()` — your flag goes stale and your render wrapper hijacks every screen forever (symptom: "after opening my new view, nothing else works"). **Route by DOM truth**:

```js
function activeView(){ const a=document.querySelector('.nav a.active'); return a?.dataset.view||'dash'; }
window.render = function(){
  const v = activeView();                 // the highlighted nav item is the only reliable source
  if (EXT_VIEWS[v]) { EXT_VIEWS[v](); return; }
  _render(); afterRenderHooks(v);
};
```

Extension nav links set the `.active` class themselves before drawing. This also fixes calls to bare `render()` from anywhere in the original code while an extension view is open.

## The patcher script

All modifications to the original file go through one re-runnable Python script:

```python
def rep(s, old, new, n=1):
    c = s.count(old)
    if c != n: print(f"!! {c} matches (expected {n}): {old[:80]}"); sys.exit(1)
    return s.replace(old, new)
```

- Splice large data blobs by **brace-matching** from `APPDATA=` (respecting strings/escapes), never by stored offsets — offsets rot.
- Anchor injections to the **last** `</body>` (`rindex`) — embedded libraries contain literal `</body>` strings.
- Extension `<style>` + `<script>` go after the main script so wraps apply.
- Keep every fix inside the patcher; post-patch manual edits are lost on the next rebuild (this happened; the fix vanished silently).

## Embedding large data (compression recipe)

Raw JSON in the HTML makes every launch parse megabytes of text. Instead:

```python
comp = base64.b64encode(zlib.compress(raw_json.encode(), 9)).decode()
expr = ('JSON.parse(pako.inflate(Uint8Array.from(atob("' + comp +
        '"),function(c){return c.charCodeAt(0)}),{to:"string"}))')
# replace the object literal span with expr; inline pako_inflate.min.js (pako@1) BEFORE the main script
```

Observed: 9.2 MB JSON → 755 KB embedded; total file 13.8 MB → 4.6 MB; decompress ~0.3 s. Use **pako v1** (`dist/pako_inflate.min.js`, ~26 KB browser IIFE build); pako v2 ships no browser bundle.

## Persistence wraps

To persist new state to the same Excel DB, wrap all three of: `buildWorkbook` (append your sheets), `parseWorkbook` (re-read them, then `ensureExt()` fallback), and the seed function. Flatten arrays to `|`-joined strings for sheet cells; JSON-string blob columns are fine for small config objects.

## UI integration without rewrites

- New nav links: create `<a data-view=...>` with your own `onclick` (original delegation was bound before they existed).
- Augment existing views from `afterRender` hooks: append/prepend cards into `#main`; guard with an id check so hooks are idempotent per render.
- Splitting lists (pending vs completed): **move** existing `<tr>` nodes into a `<details>` section — moved nodes keep their listeners and onclick attributes.
- Editors are redrawn per keystroke in many such apps: cache your injected banners by a content signature or they'll rebuild constantly.
