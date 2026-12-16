# Inch Calc

Two woodworking calculators on one page, switched with the tabs in the header.

- **Inch** — a fraction calculator for feet and inches. Type feet with the **ft** key
  (8, ft, 5, 1/2) and switch any length between feet and inches with **→ ft** / **→ in**.
  The fraction keys read like a tape measure: each row is a quarter inch. The tape under
  the answer marks where it falls.
- **Cabinet** — a drawer-box cut list calculator. Enter an opening and it
  returns a lettered cut list as you type (Part / Qty / Cut at / Set by), the plywood area
  and a sheet count.

**Live:** https://macflag.github.io/inch-calc/

Built to be installed on an iPhone home screen: open the URL in Safari, then
Share → Add to Home Screen.

## Cabinet calculator — before you trust it

The cabinet screen needs three shop-specific numbers, entered once under
Settings. They ship **blank on purpose** — nothing is guessed:

- **Plywood thickness** — the *measured* thickness, not nominal. Caliper the
  sheet you are cutting. Enter it in inches or mm.
- **Drawer slide clearance per side** — taken off each side of the opening.
- **Sheet size** — width × height of the sheet you buy. Only affects the
  sheet count.

**Drawer slide length** is also blank; it becomes the default box depth, and a
depth typed on the cabinet screen overrides it.

Until thickness and clearance are filled in, the screen shows a red banner and
refuses to produce a cut list.

Both **Surface-mount** and **Dado (captured)** bottom methods are implemented,
per Alm Fab §2.4–2.5. Dado needs a fourth setting — **Bottom panel thickness**
— since the groove width is the *bottom's* measured thickness, not the wall
stock's; the two are often different sheets. Groove depth and setback default
to 1/4" and are editable per calculation, not saved as settings.

The **bottom** part on Surface-mount is an estimate, flagged as such in the
table and in the copied text — measure the glued-up box before cutting it.
The Dado bottom is a formula, not an estimate.

**Inset front setback** (optional, on the Cabinet screen) computes how far
back to mount the slide for an inset front: front thickness + 1/8". It
doesn't feed the cut list — box parts are the same whether the front is
inset or overlay. Leave it blank for overlay fronts.

## Rounding

Both screens round to the nearest 1/16" by default. Settings → "Round to
nearest" changes it to 1/8, 1/32 or 1/64 and applies to the cut list too;
rounding is display-only, so the underlying maths keeps full precision.

## History

Each screen keeps its own on-device history in `localStorage`; nothing leaves
the phone. A saved cabinet calculation has a **Copy for vault** button that
puts a markdown block (date, inputs, and the cut list table) on the clipboard
to paste into notes by hand. There are no GitHub API calls, tokens or
auto-commits in this app — it is a static site and holds no secrets.

## Updating

The whole app is the single `index.html` file — inline CSS and JS, no build step
and no dependencies. To update it, replace `index.html`.
