# X-Neon

Herdr's default layout in a Hyper-style neon look: a dark navy window where every line is cyan, and one glowing frame runs around the terminal and up around the active tab, so the tab and the terminal read as a single shape.

![X-Neon](preview.png)

(A real screenshot of a demo space. The other spaces and agents in the sidebar were masked.)

## What you see

Left to right, the same regions as Herdr's `main` layout:

- **Sidebar**, 268 px, on `chrome` `#162033`: search box, Spaces list, a 1 px `#7fffe5` divider, Agents list, footer. The selected space sits on `selected` `#26375a`.
- **Tab bar**, 46 px tall, on `chrome`. Inactive tabs are plain 12.5 px `muted` `#8b9bb4` text with no background. The active tab is filled with the terminal's `background` `#0b1020`, has 9 px rounded top corners and a 1 px `#7fffe5` line on its top, left and right. It has no bottom line: it opens into the terminal below.
- **Terminal sheet**, filling the rest, on `background` `#0b1020`, 8 px from the window's right edge and 5 px from the bottom. A square 1 px `#7fffe5` frame runs around it. Its top edge stops at the active tab and continues up around it.
- **Halo.** Outside the frame, all the way round the sheet and the active tab: 1 px of `#3c8781`, then 2 px of `#213e4a`. The halo's top corners over the tab are rounded (10 px and 12 px); everywhere else it is square.
- **Split panes** are divided by a 1 px `#7fffe5` line. The focused pane gets a 1 px `#7fffe5` outline.
- **Theme `x-neon`:** terminal text `#e6edf3`, cursor `#ffd166`, selection `#245052`, accent `#64f4d4`, every panel border `#7fffe5`. ANSI 0–7: `#0b1020 #ff6b6b #7ae582 #ffd166 #5cc8ff #ff7ac6 #64f4d4 #d6deeb`; 8–15: `#4b5565 #ff8585 #9cffb0 #ffe08a #8ad8ff #ffa3d7 #9bf9e2 #ffffff`.

## How it behaves

- Everything works as in `main`: tabs select on click, rename on double-click, reorder by drag, close with the × on the active tab, overflow into `‹ n` / `n ›` pills; Files and Changes open the side panel inside the sheet.
- Selecting another tab moves the opening in the frame to that tab at once.
- Agent statuses keep their meaning and take the theme's colors: working `#ffd166` (spinner on the tab), blocked `#ff6b6b` and done `#7ae582` (6 px dot on the tab), idle `#8b9bb4`.
- Hovering an inactive tab fills it with `hover` `#1d2a43`. It stops 4 px above the bar's bottom, so the fill never covers the frame.
- With the sidebar hidden, the sheet gets an 8 px left margin and the frame's top edge starts there.
- When a full-screen program paints its own background, the active tab takes that color, as in `main`.

## Built from

- `themes/x-neon.json`: the colors above. It is named like the layout, so Settings offers it only there. The layout's root sets `"theme": "x-neon"`.
- `layouts/x-neon.json`: a clone of `main` (Herdr 0.1.21) with these changes:
  - `tabs` block uses the `neon-tabs` mod.
  - `sheet` has no `corners`, `radius` or `border`; its `divider` is `{ "width": 1, "color": "#7fffe5" }`.
  - `main` block: `background` `#7fffe5` (shows in the 1 px pane gap), pane `focus` `{ "width": 1, "color": "#7fffe5" }`.
  - `sidebar-lists` divider color `#7fffe5`.
  - `work-bottom` is 5 px.
  - The frame's left, right and bottom sides are layout nodes wrapped around `sheet`, innermost first. Each ring is a column holding a row and a bottom line; the row holds a left line, the previous ring (or `sheet`) and a right line. Lines are empty rows (`"children": []`) with a fixed `size` and a `background`:
    - ring 0 (`frame-col-0`, `frame-row-0`, `frame-l0`, `frame-r0`, `frame-b0`): 1 px `#7fffe5`
    - ring 1 (`frame-…-1`): 1 px `#3c8781`
    - ring 2 (`frame-…-2`): 2 px `#213e4a`
  - Every wrapper has `"resizable": false`.
- `mods/neon-tabs`: a clone of Herdr's shipped `sheet-tabs` mod (Apache-2.0) with these changes in `main.js`:
  - constants `NEON = "#7fffe5"`, `HALO1 = "#3c8781"`, `HALO2 = "#213e4a"`.
  - The frame's top side: three absolutely placed boxes at the bottom of the tab row, added before the tabs so the tabs paint over them. With `edge` = 8 when `sheet-left-margin` is shown, else 0: `left(edge).right(8).h(4)` in `HALO2`, `left(edge+2).right(10).h(2)` in `HALO1`, `left(edge+3).right(11).h(1)` in `NEON`.
  - Active tab: height `TAB_HEIGHT - 3` (32 px), `border_t(1).border_l(1).border_r(1)` in `NEON`. Its slot gets `items_end().px(3)` and two absolute halo boxes behind the tab: `left(0).right(0).top(0).bottom(2).rounded_t(12)` in `HALO2`, `left(2).right(2).top(2).bottom(1).rounded_t(10)` in `HALO1`.
  - Inactive tabs: height `TAB_HEIGHT - 4` (31 px), slot aligned to the top.
  - The curved "foot" SVGs beside the active tab are gone.
  - The fades over tabs that scroll out are `top(0).bottom(4)` instead of full height, so they don't cover the frame's top edge.
- Shipped mods used as they are: `sheet-side`, `sheet-pane`, `files`, `changes`, `menu`, `new-menu`.
- `herdr` functions in `neon-tabs`: the same as `sheet-tabs` (`spaces`, `panes`, `layout`, `theme`, `settings`, `window`, `shared`, `run`, `openOverlay`). No programs run, no network, no files read.

## Watch out

- **Herdr has no colored shadows** (`shadow` is `sm`, `md` or `lg` only), so the glow is two flat rings. Their colors are `#64f4d4` pre-mixed over `chrome` `#162033`, because translucent rings stack differently in the layout (side by side) and in the mod (on top of each other). Change `chrome` and both halo colors need mixing again, in the layout and in `main.js`.
- **`border` on a layout node has no per-side form**, which is why three sides of the frame are 1 px layout nodes and the fourth is drawn by the tab mod. A node `border` on `sheet` would put a line under the active tab.
- **A row or column without `children` is rejected** ("missing field `children`"). Line nodes need `"children": []`.
- **The frame is square.** `corners` and `radius` on `sheet` don't work with this build: the sides are separate nodes.
- The top edge is positioned from the layout's margins: 8 px on the right, and on the left 8 px or 0 depending on whether `sheet-left-margin` is hidden. Change those margins and the three boxes in `main.js` must follow.
- The active tab must reach the bottom of the tab row to cover the top edge. Padding under the tab row breaks the join.
- **Pane gaps** (Settings > Look) other than Off turn the panes into rounded cards with their own 1 px `#7fffe5` border on a `chrome` sheet, inside the square frame: two lines, a gap apart. Checked at 4; the look is designed for Off.
- Made for the dark theme only. Built and checked on Herdr 0.1.21, macOS.
- `neon-tabs` is a copy: it doesn't get later fixes to Herdr's `sheet-tabs`.

## Done when

- `herdr-app check ~/.config/herdr-app/mods/neon-tabs` passes, and after `layout.switch {"name":"x-neon"}`, `herdr-app status` shows `"layout": "x-neon"` and `errors: []`.
- `herdr-app shot` shows the cyan frame around the terminal with no line between the active tab and the terminal, and a line under every other part of the tab bar.
- Selecting another tab moves the opening to it.
- A split shows a cyan line between the panes.
- Hiding the sidebar leaves the frame closed at its top-left corner, 8 px from the window edge.
- With more tabs than fit, the line under the tab bar stays unbroken under the fade and the `n ›` pill.
