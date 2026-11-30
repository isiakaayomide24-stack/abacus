# Abacus

A spreadsheet with a calculation engine written from scratch in plain JavaScript. No framework, no build step, no runtime libraries.

![Abacus — a spreadsheet with a hand-written engine](preview.png)

Open `index.html` and the sample twelve-month model loads immediately. Change a figure, type a formula, or widen the assumptions at the bottom of the sheet; every dependent cell recalculates in the same pass.

## What it does

- **Hand-written formula engine** — tokeniser, recursive-descent parser, evaluator, and error model.
- **Real references** — `A1`, `$B$24`, ranges like `B5:B16`, and absolute anchors.
- **24 functions** — `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `COUNTA`, `IF`, `IFERROR`, `AND`, `OR`, `NOT`, `ROUND`, `ABS`, `SQRT`, `POWER`, `MOD`, `CONCAT`, `LEN`, `LEFT`, `RIGHT`, `MID`, `UPPER`, `LOWER`, `TRIM`.
- **Dependency handling** — values are memoised per pass, evaluated depth-first, and circular references resolve to `#CYCLE!` instead of hanging the tab.
- **Lazy branches** — `IF` and `IFERROR` only evaluate the branch they need, so a guard like `IF(A1=0,"",B1/A1)` is safe.
- **Keyboard editing** — arrows move, Shift extends, F2 or double-click edits, Enter and Tab commit, Escape cancels.
- **Range operations** — copy, cut, paste as TSV, clear contents, bold, italic, alignment, and five number formats.
- **Undo and redo** — snapshot-based, 80 steps deep, with toolbar buttons and shortcuts.
- **CSV** — import drops a file in at A1; export writes the used range as values.
- **Autosave** — the sheet is stored in `localStorage`; nothing is uploaded.
- **Accessible grid** — ARIA roles, an active-cell description, visible focus, and reduced-motion support.

## The sample model

The sheet is a twelve-month studio runway. Revenue grows from `$4,200` at 9% a month, costs from `$9,100` at 1.5%, and cash starts at `$48,000`. Net, cash, totals, average, best and worst months, and the runway column are all formulas. Editing `B24`, `B25`, or `B26` changes the whole model.

## Formula language

| Piece | Examples |
| --- | --- |
| Numbers | `42`, `3.14`, `1.5e3` |
| Text | `"hello"`, `"a" & "b"` |
| Booleans | `TRUE`, `FALSE`, `1 < 2` |
| References | `A1`, `$B$24`, `C5:D9` |
| Operators | `+ - * / ^ & = <> < > <= >=` |
| Functions | `SUM(B5:B16)`, `IF(D5<0,"burn","profit")` |

Precedence follows spreadsheet convention: comparison, concatenation, addition, multiplication, power, unary minus. Parentheses group anything.

Errors are explicit: `#REF!`, `#VALUE!`, `#DIV/0!`, `#NAME?`, `#NUM!`, `#ERROR!`, and `#CYCLE!`.

## How a recalculation works

1. Every cell with a leading `=` is parsed into a syntax tree.
2. The evaluator asks for a cell by name. If the value is already memoised for this pass, it is returned immediately.
3. Otherwise the cell joins a visiting set and its tree is evaluated. References recurse into other cells.
4. A reference back into the visiting set resolves to `#CYCLE!`, which propagates like any other error.
5. Results are written into a value map, then the grid re-renders values, formatting, selection, and the status bar.

There is no incremental cache between passes. The sheet is small enough — 1,560 cells — that a full pass is instant and much easier to reason about.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure, toolbar, grid container, method notes |
| `styles.css` | Ledger-paper design system, grid, responsive rules |
| `script.js` | Tokeniser, parser, evaluator, functions, grid, input, storage, CSV |
| `preview.png` | Screenshot used above |
| `SETUP_GITHUB.md` | Publishing walkthrough |
| `setup-git.ps1` | Initialises the repository and first commit |
| `LICENSE` | MIT licence |

## Run it

Open `index.html` in a modern browser. Or serve the folder:

```bash
cd abacus
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Limits

- One sheet, 26 columns and 60 rows. No merged cells or column resizing.
- No relative-reference rewriting when pasting or filling; pasted formulas keep their original references.
- Weekends, dates, and currencies are numbers and text, not typed values.
- CSV export writes computed values, so formulas are not round-tripped.
- The font stylesheet is the only network request. Everything else runs locally.

## Licence

MIT © 2026 Ayomide Isiaka
