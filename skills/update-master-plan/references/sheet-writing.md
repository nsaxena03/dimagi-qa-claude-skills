# Reading and writing master sheets through the browser

These steps use **Claude in Chrome**, the user's own Chrome where they're signed in to Google. If a first-party Google Sheets connector is available, prefer it and skip the browser mechanics. The rules on what to touch still apply.

## Reading

- **Tab list.** Open `https://docs.google.com/spreadsheets/d/<id>/edit`, then run JS: `[...document.querySelectorAll('.docs-sheet-tab-name')].map(e=>e.textContent)`.
- **Tab contents.** Navigate to `https://docs.google.com/spreadsheets/d/<id>/gviz/tq?tqx=out:html&headers=0&sheet=<URL-encoded tab name>`, then call `get_page_text`. Returning fetched sheet text straight from `javascript_tool` usually gets blocked, so read it as a page.
  - gviz drops empty leading columns. Confirm the real column letters on the sheet itself before relying on them.
- **Searching tabs for existing coverage.** Fetch each tab's CSV inside `javascript_tool`, but return only counts and short sanitised snippets of matching rows (strip URLs and punctuation). Full text gets blocked.
- **Formulas.** Select a cell through the Name Box, then zoom-screenshot the formula bar.

## Adding a new tab

1. Right-click a recent workflow tab with the same layout and choose **Duplicate**. The copy inherits the column widths, header style and Status dropdown, and is placed right after the source.
2. Double-click the copy, select all, type the new name, press Enter.
3. Overwrite the copied case rows with the new rows (see Pasting). If the source had more rows than you're writing, clear the leftovers.

## Appending to an existing tab

Find the last used row, write from the next row, and continue the ID sequence. Afterwards, check Data > Data validation covers the new Status cells, and extend the rule's range if not.

## Pasting multi-line cells

Build the rows as quoted TSV: wrap every cell in `"…"` and double any inner quotes. Line breaks inside quotes stay inside the cell. Then:

1. Select the start cell through the Name Box (click it, Ctrl+A, type `A2`, Enter).
2. Dispatch a synthetic paste on the grid's input element:

```js
const dt = new DataTransfer(); dt.setData('text/plain', tsv);
document.activeElement.dispatchEvent(new ClipboardEvent('paste', {clipboardData: dt, bubbles: true, cancelable: true}));
```

`activeElement` should be the `cell-input` element. This doesn't touch the OS clipboard and keeps the cells' existing formatting.

**Don't** use `navigator.clipboard.writeText` plus Ctrl+Shift+V. The keypress pasted the user's own clipboard instead of the text that was written. If anything lands wrong, Escape, then Ctrl+Z straight away, re-check, and tell the user.

## Test Tracker row

- If the tracker grid has no spare row, use the bottom "Add [n] more rows" control with n = 1. The right-click "Insert row below" menu item didn't take reliably.
- Copy the result-formula cells (F:M) from a working row into the new row, so it inherits styling and formulas. Then type the tab name in column A, exactly as the tab is named.
- Retype the count formulas so they point at the tab's real Status column (E on the web layout), for Pass, Fail, N/A and Blocking.
- For the blank / Unanswered count, count only real case rows, so section rows and empty rows aren't counted. Case IDs contain `_`:
  `=countifs(INDIRECT("'"&A22&"'!"&"E2:E1000"), "", INDIRECT("'"&A22&"'!"&"A2:A1000"), "*_*")`
- Check the Total equals the number of cases.

## Section rows

- To add one: select `A<n>:G<n>` (all of the tab's columns) through the Name Box, then Format menu (`alt+o`) > Merge cells > Merge all. Then Ctrl+B, Ctrl+Shift+E, and Fill colour > light yellow 1.
- In a narrow window the toolbar hides Fill colour behind the ⋮ overflow button.
- Merging also clears the Status dropdown from the section row's E cell, so check Data > Data validation afterwards.
- Copying a format from another spreadsheet (Ctrl+Alt+V) did not work, so format the row directly.

## Renaming a tab

Use right-click on the tab > **Rename**. Double-clicking the tab plus Ctrl+A is unreliable: if the rename box doesn't open, Ctrl+A selects the whole grid. Afterwards, read the tab back and check nothing else changed.

## Working style

- Screenshots of a Sheets tab often time out. Use `find` / `read_page` for element refs, and zoom on small regions.
- Batch predictable click and type sequences with `browser_batch`.
- Close any helper tabs you opened.
