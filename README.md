# fm-walkthroughs — legacy mirror

Canonical source is `Financial-Math-Hub`. This repo exists only so the QR codes
printed on Unit 3 Day 1–3 student handouts keep resolving.

`index.html` here is the spreadsheet walkthrough itself, because the printed
codes point at the bare repo root.

Do not edit `engine.js` or any `lesson-*.js` here. Edit them in
`Financial-Math-Hub` and copy across. Retire this repo once no printed packet
points at it.

## Routes

    /                 -> Three Portfolios, Same Money (default)
    /?lesson=u3d1     -> Why Start Early?
    /?lesson=u3d2     -> What a Share Is Worth
    /?lesson=u3d3     -> Three Portfolios, Same Money
    /?lesson=u2d3     -> Jordan's Payoff Network

## Adding a lesson

Two lines in `index.html`: one `import`, one entry in the `LESSONS` map.
