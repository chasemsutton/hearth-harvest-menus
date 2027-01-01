# Hearth and Harvest: fixes and new menus

This is for the AI (or person) working on the game, a Godot 4.5.1 web export with canvas menus. It has two jobs for you.

1. **Apply the fixes** in [fixes.md](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/fixes.md). Do the overheating fix first.
2. **Build the new menus** exactly as designed here. Every label, icon, price, color, size and position is in these files, so copy the values. Don't redraw it from the pictures, redesign it, shorten it or drop features.

The game's own code isn't here. File names in fixes.md such as `farm.js` are files in the game.

The design is a working web page. Godot can't run that page inside the game, so rebuild it as Godot scenes using the files below.

## Files

| File | What it is |
|---|---|
| [fixes.md](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/fixes.md) | The overheating fix with code, blurry text, and small bugs |
| [menus/pages.json](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/menus/pages.json) | The tabs, every page and what is on it |
| [menus/features-1.json](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/menus/features-1.json) | Every feature, part 1 of 2: label, price, lock, text and button (starts with the Farm menu) |
| [menus/features-2.json](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/menus/features-2.json) | Every feature, part 2 of 2: label, price, lock, text and button |
| [menus/moved.json](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/menus/moved.json) | Where each old menu item moved (`old_to_new`) |
| [source/data.js](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/source/data.js) | The same content as the mockup uses it |
| [source/app.js](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/source/app.js) | All the pages and how they behave |
| [source/styles.css](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/source/styles.css) | Exact sizes, colors and corners |
| [source/icons.js](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/source/icons.js) | All 98 icons in one file. They're also separate SVGs in `icons/`, which Godot imports |
| `layout/` | Exact position, size, color and font of everything on 40 screens (links below) |
| `screens/` | Pictures of the same screens, to check your work against |
| `art/` | Building and crew pictures cut from game screenshots. Placeholders: render the game's own models at the same crop |
| [mockup.html](mockup.html) | The whole working mockup in one file. Open it in a browser |

If you can use git: `git clone https://github.com/chasemsutton/hearth-harvest-menus.git`

## Reading the source

- `X` in the data is every feature: `n` name, `i` icon, `p` price or short fact, `L` what unlocks it, `d` text, `r` facts, `a` button, `k` tiles shown inside it, `go` a page it jumps to.
- `SC` in the code is the 23 pages. `farm()` is the farm screen, `X.menu` and `menuLinks` are the Farm menu, `sheet()` is the panel that slides up, and `M` is the tabs.
- Each CSS class is one reusable piece: `.t` tile, `.row` wide row, `.card` card, `.seg` switch, `.go` main button, `.pill` top pill, `.sheet` panel, `.strip` job bar. Make each one a small scene with a `StyleBoxFlat`.

## Layout files

Sizes are in pixels on a 390 px wide phone. `rect` is `[x, y, width, height]` measured from the top left of the screen.

- `fill`, `radius`, `border`, `shadow`, `opacity`: a `StyleBoxFlat` on a `Panel` or `PanelContainer`
- The bottom tab bar (`nav`) has its border on the top edge only
- `layout.type`: `hbox`, `vbox` or `grid`, with `gap`, `pad` (top, right, bottom, left) and `columns`. Use `HBoxContainer`, `VBoxContainer` and `GridContainer`, so it also fits other screen widths
- `icon`: a file in `icons/`. `tint` is the color to set with `modulate` (those icons are white)
- `text`: a `Label` with the given `font`, `size`, `weight`, `color` and `align`
- `opens`: the feature in `menus/` this button opens. `goes_to`: the page it jumps to
- `clip`: cut off anything outside the rounded corners
- `icon: "inline"`: the progress ring around the sun in the day pill. 25 px, 3 px line, `#ffcf5e` on white at 20%

Screens taller than 760 px show the whole scrolling page. In the game the header and page tabs stay put, the middle scrolls, and the bottom tabs are fixed at 62 px tall.

## Look

| Use | Color |
|---|---|
| Background | `#173c34` |
| Page tab, money pill | `#2f6a59` |
| Cards | `#fff6df` |
| Tiles inside a card | `#f3e6c2` |
| Selected, secondary button | `#ffcf5e` |
| Main button | `#4f8f34`, 3 px darker lower edge `#33651f` |
| Warning | `#cf4527`, as text `#a8341a` |
| Wood sign | `#a8642f`, border `#7c431a` |
| Text / quiet text / price | `#1d352e` / `#52665c` / `#35691e` |

Fonts: [Fredoka](https://fonts.google.com/specimen/Fredoka) 600 for titles, names and buttons. [Nunito](https://fonts.google.com/specimen/Nunito) 600 for everything else. Both are free to ship in a game. Nothing is smaller than 13 px, and every menu button is at least 40 px tall.

## How it behaves

- Six bottom tabs: Farm, Grow, Sell, Crew, Build, Home. All but Farm have up to five pages.
- Farm goes back to the farm. Once there, the tab reads Menu and opens the Farm menu: family, land, equipment, manager, income, bills, my farms, sound, settings and save.
- The game is paused while the Farm menu or any page is open, and both say so.
- Tapping a tile opens a panel from the bottom with the details and the button that does it. Panels can open other panels, with a back arrow.
- The speed pill is always on the farm screen. It opens 1×, 5×, 15× and 90×.
- The bar above the tabs shows one job. The arrow skips to the next, and tapping the job opens the full list.
- Pins show only on buildings that need something. The bubble under the stand shows what people want today.
- A lock shows what opens a feature. Locked features stay visible.
- The search button finds any feature by its old or new name.

## Check before calling it done

1. Every feature in `menus/` can be reached.
2. Every line in `menus/moved.json` leads somewhere.
3. Each screen matches its picture at 390 px wide, and nothing is cut off at 360 px.
4. Prices and amounts come from the game. The ones here are samples from one farm, and a few are made up.

## Every screen

| Screen | Exact layout | Picture |
|---|---|---|
| farm | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/farm.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/farm.png) |
| farm-b_shed | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/farm-b_shed.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/farm-b_shed.png) |
| farm-edit | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/farm-edit.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/farm-edit.png) |
| farm-menu | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/farm-menu.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/farm-menu.png) |
| farm-speed | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/farm-speed.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/farm-speed.png) |
| farm-todo | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/farm-todo.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/farm-todo.png) |
| grow-animals | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/grow-animals.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/grow-animals.png) |
| grow-beds | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/grow-beds.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/grow-beds.png) |
| grow-beds-b_bed1 | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/grow-beds-b_bed1.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/grow-beds-b_bed1.png) |
| grow-beds-plan | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/grow-beds-plan.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/grow-beds-plan.png) |
| grow-care | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/grow-care.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/grow-care.png) |
| grow-supplies | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/grow-supplies.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/grow-supplies.png) |
| sell-buyers | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-buyers.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-buyers.png) |
| sell-buyers-contracts | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-buyers-contracts.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-buyers-contracts.png) |
| sell-demand | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-demand.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-demand.png) |
| sell-demand-clear | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-demand-clear.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-demand-clear.png) |
| sell-demand-p_bean | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-demand-p_bean.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-demand-p_bean.png) |
| sell-demand-prices | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-demand-prices.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-demand-prices.png) |
| sell-packing | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-packing.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-packing.png) |
| sell-places | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-places.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-places.png) |
| sell-results | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/sell-results.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/sell-results.png) |
| crew-hiring | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/crew-hiring.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/crew-hiring.png) |
| crew-machines | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/crew-machines.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/crew-machines.png) |
| crew-manager | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/crew-manager.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/crew-manager.png) |
| crew-people | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/crew-people.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/crew-people.png) |
| crew-people-w_ivy | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/crew-people-w_ivy.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/crew-people-w_ivy.png) |
| crew-tools | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/crew-tools.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/crew-tools.png) |
| build-land | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/build-land.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/build-land.png) |
| build-map | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/build-map.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/build-map.png) |
| build-shop | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/build-shop.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/build-shop.png) |
| build-upkeep | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/build-upkeep.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/build-upkeep.png) |
| build-upkeep-equip | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/build-upkeep-equip.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/build-upkeep-equip.png) |
| home-budget | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/home-budget.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/home-budget.png) |
| home-budget-b6 | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/home-budget-b6.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/home-budget-b6.png) |
| home-budget-bx | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/home-budget-bx.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/home-budget-bx.png) |
| home-family | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/home-family.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/home-family.png) |
| home-family-retire | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/home-family-retire.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/home-family-retire.png) |
| home-jobs | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/home-jobs.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/home-jobs.png) |
| home-loan | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/home-loan.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/home-loan.png) |
| home-saves | [layout](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/layout/home-saves.json) | [picture](https://raw.githubusercontent.com/chasemsutton/hearth-harvest-menus/main/screens/home-saves.png) |
