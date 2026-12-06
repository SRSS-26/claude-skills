# Testing single-file apps headlessly (jsdom)

Every build gets verified by booting the **actual delivered file** and driving it. Syntax checks are necessary but nowhere near sufficient.

## Layered verification

1. `node --check` on **every** extracted `<script>` block (regex `<script(?![^>]*src=)[^>]*>(.*?)</script>` with re.S; write each to a temp file — stdin checking is unreliable for MB-scale blocks).
2. Unit smoke of extension logic with stubbed globals (fast, catches wiring).
3. **Full integration in jsdom** — the layer that actually catches shipped bugs.

## Boot harness template

```js
const {JSDOM, VirtualConsole} = require('jsdom');
const vc = new VirtualConsole();               // route or collect errors
const dom = new JSDOM(fs.readFileSync(APP,'utf8'), {
  runScripts:'dangerously', pretendToBeVisual:true,
  url:'https://app.local/', virtualConsole:vc });
const w = dom.window;
w.alert=()=>{}; w.confirm=()=>true; w.prompt=()=>'test input';
setTimeout(() => { /* assertions */ }, 5000);  // let boot + timers settle
```

Gotchas: `vc.sendTo` doesn't exist in current jsdom — use `vc.on('jsdomError'|...)`. Node Buffers are cross-realm — build typed arrays *in the window realm* (`new w.Uint8Array(...)`) before handing bytes to in-page libraries, or reads silently return empty. Exit explicitly (`process.exit`) — app intervals keep Node alive.

## THE click rule

**Programmatic navigation lies.** `w.go('view')` exercises your routing wrapper; **users click anchors**, whose original handlers may bypass `go()` entirely. A navigation-freeze bug survived 100+ programmatic tests and reproduced on the *first* real-click test:

```js
const click = v => w.document.querySelector(`.nav a[data-view="${v}"]`)
                    .dispatchEvent(new w.MouseEvent('click',{bubbles:true}));
click('newview'); click('orders'); // assert #main actually changed
```

Always include a suite that walks mixed sequences (extension view → original view → extension → original) via real clicks, asserting each screen's content. Same principle for grids: dispatch real `change` events on inputs rather than mutating state.

## Test end-to-end flows, not just functions

Drive the real path: open editor via the app's own functions, set DOM fields, call the real save, then assert on state — this catches policy gates (a "failing" test once turned out to be the app *correctly blocking* a price increase pending CS approval; know the app's business rules before calling something a bug). Round-trip persistence: build workbook → `XLSX.write` → wipe state keys → `parseWorkbook` → assert survival.

## Baseline discipline

Count assertions (records, orders, vendors) **will** break when data legitimately grows. Treat each failure as a question: intentional change (update baseline, note why) or regression (fix). Never pre-emptively loosen assertions — exact counts caught real extraction bugs. Keep all suites runnable in one sweep and run the full battery before every publish.

## Fixture realism

Build test fixtures with the app's own constructors (`blankCSItem()` etc.), not hand-rolled objects — a hand-made item missing the editor's expected quote slots produced a fake "bug". When a needed private function isn't reachable, test through the public path that uses it.
