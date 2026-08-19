# Financial Math — spreadsheet walkthroughs

Static, no build step, no dependencies. Serve the folder and it runs.

## Deploying to GitHub Pages

1. Push this folder to a repo.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
3. Students open `https://<user>.github.io/<repo>/`.

Local check: `python3 -m http.server 8000` then open `http://localhost:8000`.
(Opening `index.html` directly from disk will not work — ES modules need a
server. Any static host is fine.)

## Files

| file | what it is |
|---|---|
| `engine.js` | The spreadsheet: tokenizer, parser, evaluator. Formula syntax matches Google Sheets and Excel. |
| `index.html` | The shell: grid, formula bar, step panel, validation. Contains no lesson content. |
| `lesson-u2d3.js` | Unit 2 Day 3 — Jordan's payoff network. |

## Writing another walkthrough

Copy `lesson-u2d3.js`, change the contents, and point the import in
`index.html` at the new file. Nothing else changes.

```js
export const lesson = {
  id, unit, title, blurb,
  rows, cols,
  given: { A1: 'PRINTED FOR THE STUDENT', B4: 840 },   // locked cells
  steps: [{
    title, body, hint,
    targets: [
      { cell: 'F11', value: 1, mustBeFormula: true },  // must be a real formula
      { cell: 'B20', value: 'Auto loan', text: true }, // case-insensitive text
      { cell: 'E4',  value: 1 },                       // a typed number is fine
    ],
    note: 'Shown only after the step passes.',
  }],
  closing: { title, body },
};
```

`mustBeFormula` is the one worth using deliberately: it rejects a student
who computes the answer in their head and types the number.

## Supported functions

`SUM` `COUNT` `AVERAGE` `MIN` `MAX` `ABS` `ROUND` `IF` `SUMPRODUCT`,
plus `+ - * / ^`, comparisons, parentheses, cell refs (`A1`, `$B$2`) and
ranges (`B11:E11`). Errors reported: circular reference, division by
zero, unknown function, malformed formula.

## Known limits

- Progress is not saved. Reloading restarts the walkthrough.
- No fill-down. Repeated formulas are typed per cell, which is slower but
  makes the pattern visible — a reasonable trade for a first pass, and a
  candidate for the next one.
- One lesson per page. Multi-lesson routing is not built yet.
