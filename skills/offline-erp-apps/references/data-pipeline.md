# Data pipelines: Excel extraction, canonicalization, merging

Rebuilding an app's database from real business files (per-supplier work-order workbooks, ERP exports, requisition PDFs) is a pipeline with verification gates — never an ad-hoc edit.

## Extraction rules (learned the hard way)

- **Map columns by header text, never position.** Build a header vocabulary per source ("Item Name", "Name of Item", "Description"; "Qty", "Req. Qty"; "Unit Price", "Price In $"...). Currency detection also lives in headers (`Amount (usd)`, `Price In $` → USD).
- **Prose guard.** Lines like "Please arrange to supply the below mentioned items…" sit adjacent to header rows and will merge into data if unguarded — one missing guard once corrupted 91% of records. Reject rows whose "item" cell is long, sentence-like, or contains request phrasing.
- **Wrapped-cell continuation.** A row with item text but no serial, qty, or price continues the previous item's name.
- **Two-column blocks.** Signature/contact blocks are often side-by-side columns (left = sender, right = the data you want). Detect the anchor cell's column index and read only cells at ≥ that index; naive row-joins merge both people into one name.
- **Strip empty economics.** Drop lines with zero/absent qty AND price; keep qty-only lines as order lines without price records.
- **Stable IDs always.** Records without a natural ref get generated stable IDs; duplicate refs get suffixes. Silent ID-less records break every click-through later.
- **Old `.xls`** needs `xlrd`; dates are serials: `datetime(1899,12,30) + timedelta(days=serial)`.

## Canonicalization

- **Suppliers:** anchor canonical identity to the *file name* (one file = one supplier), display name = most frequent valid company line from address blocks (validated: not a phone, address, or person). When matching external names, compare on a stripped key (lowercase alphanumerics minus generic suffixes: ltd, limited, co, corporation, enterprise, traders, bd, bangladesh…). Keep genuinely distinct entities (principal vs local agent) separate.
- **Items:** auto-merge only what is identical after case/whitespace/punctuation stripping (`[^A-Z0-9]` removed). Near-matches (similarity > ~0.93) go to a **human review sheet**, never auto-merged. Provide an in-app merge tool that renames across *every* collection (history, orders, quotes, contracts, master) and logs each merge.
- Carry per-item metadata forward across rebuilds by normalized-key match (trial flags, categories, target prices).

## Merge policy (authoritative source)

When the user supplies "the real records" (ERP exports) to merge over app data, agree the policy explicitly, then implement exactly:

1. **Match** external records to existing orders by supplier-key + item-key + date window (±~120 d) + qty tolerance (~2%).
2. **Conflicts: authoritative source wins** — correct the order line and its history rows to the authoritative value, but *flag* the change (`priceCorrected: 'Main ERP'`) and log old→new in an audit sheet. Never delete the trace.
3. **Never auto-correct across currencies.** BDT-vs-USD conflicts go to a review sheet for the human.
4. **Unmatched authoritative records** become new history rows tagged with their source — and, if the user confirms the source is the primary record, generate order records from them (grouped by requisition + supplier) so the register is complete.
5. **Existing records with no authoritative counterpart are kept** (the export may only cover some categories). State this interpretation to the user — "not matching → skip it" is ambiguous and deleting unmatched data destroys categories the export didn't include.
6. Dedupe additions on a full key (item, supplier, price, date, qty).
7. **Record price semantics** on every merged row (`Excl. VAT & Tax`, `Landed cost — incl. freight, duty, C&F`) — comparisons are meaningless without basis, and users often correct the basis after the fact; make it one field flip.
8. Beware sibling files that *look* like master registers but are per-department exports (a "Requisition_Finance" file contained only Finance-department expense reqs — zero overlap with procurement; merging its 44k rows would have polluted the price DB). Verify overlap before trusting a file's implied scope; use such files as reference lookups only, and tell the user what you decided and why.

## Verification gates

After every pipeline run: reconcile record counts against a stated expectation, spot-check known truths with the user (e.g., machine totals reconciling to an exact known number revealed two wrong sub-counts), and ship a styled audit workbook (summary, per-source counts with SUM formulas, canonical maps, review pairs, corrections, currency conflicts). Update test baselines *deliberately* when counts change by design.
