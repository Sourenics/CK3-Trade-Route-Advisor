<p align="center"><img src="mod/trade_route_advisor/thumbnail.png" width="256" alt="Trade Route Advisor"></p>

# Trade Route Advisor

A Crusader Kings III mod that helps you plan trade routes. When you plan a **distribution route**, it highlights on the map which markets of your realm are the best destinations for it and explains why. When you **commission a trade route** from a merchant, it shows what your realm lacks in that market and which goods would cover it. Republics and merchants also get the game's hidden **Best trades** suggestions when they plan a profit route.

- **Game version:** 1.21.x
- **Mod version:** 1.0.1
- **Author:** [Sourenics](https://github.com/Sourenics)
- **Steam Workshop:** [Trade Route Advisor](https://steamcommunity.com/sharedfiles/filedetails/?id=3851105260)

## Features

### Destination advisor (distribution routes)

- **Evaluate destinations.** A new button at the bottom of the distribution route planner, under the game's **Results** and **Needs** tabs. The start market is the first market of the route you are planning, or the market of your capital if you have not picked one yet. The line under the button shows which one is used.
- **What it checks.** Every market in your realm that a distribution route of yours could connect: markets owned by you or by your vassals. For each one, it looks at the basic goods that distribution routes carry (grain, millet, rice, meat, fish, horses, cattle, silver, gold, iron, copper, beer, wine, wood, hemp and stone) in both directions: surplus in one market meeting an unmet need in the other, either for the good itself or for its goods category (cattle also meets a Beasts of Burden need, for example).
- **Colours on the map:**
  - **Green:** the best destinations (at least 60% of the best score).
  - **Pale green:** useful, but weaker.
  - **Blue:** the start market.
  - **Amber:** markets already connected to the start market by one of your distribution routes.
  - No colour: nothing worth moving between the two markets.
- **Why a market is coloured.** A small badge on each coloured market opens a tooltip with the goods that would flow each way. On amber markets it shows what your existing route sells each way and whether it met any needs last month, so you can spot routes worth replacing.
- **Summary line.** For example: From León: 2 best, 3 useful, 2 already on a route, of 10 markets checked.
- **Clear.** Removes the highlights. They are also removed when you close, confirm or discard the planner.
- **Then check the details in the game's own panel.** Click a highlighted market: the planner's **Results** tab shows what the route changes for your holdings, and its **Needs** tab the exact needs it meets in each market.

### Commission window

When you commission a trade route from a merchant:

- **Your realm's biggest needs.** Above the list of goods, the six biggest unmet needs of your realm in the selected market, with the game's tooltip of the holdings that need them.
- **Recommended goods.** Goods the merchant can bring and the market lacks, the good itself or its category, glow green: brighter for a shortfall of 50 or more, softer from 10.

### Best trades (republics and merchants)

The trade route planner already computes a list of the best trades in range, but vanilla only shows it in debug mode. This mod shows it during normal play when you plan a profit route. Clicking a suggestion adds it to your route.

### How the score works

The game only lets scripts compare market figures against a number, so each good scores one point for every threshold (5, 10, 25, 50, 100 and 200 units) that both the surplus on one side and the unmet need on the other exceed. Flows of 5 units or less are ignored.

### Limitations

- The map advisor uses the needs of the whole market, not only those of your holdings. The commission window uses your realm's needs.
- Market figures already include what your current routes move. When you edit an existing route, the other markets are scored with that route still in place.
- Goods of the same category can each count the same category need, so a category may weigh a little more than it really does.
- Road connections are not checked.
- The result is a snapshot: evaluate again after changing the start market or after time passes.

### Languages

The texts are in English and Spanish; players using any other game language see them in English. Translations are welcome: open an [issue](../../issues/new/choose) or post them on the Steam Workshop page.

## Installation

### Steam Workshop

Subscribe on the Steam Workshop page and enable the mod in the Paradox launcher.

### Manual

1. Download this repository (green **Code** button → **Download ZIP**).
2. Copy the contents of the `mod/` folder (`trade_route_advisor/` and `trade_route_advisor.mod`) into:
   - **Windows:** `Documents/Paradox Interactive/Crusader Kings III/mod/`
   - **Linux:** `~/.local/share/Paradox Interactive/Crusader Kings III/mod/`
   - **macOS:** `~/Documents/Paradox Interactive/Crusader Kings III/mod/`
3. Enable **Trade Route Advisor** in the Paradox launcher.

## Compatibility

- The mod itself needs no DLC to load. Merchant and republic governments come with the **Silk & Silver** expansion, so the **Best trades** panel (profit routes) and, as far as we know, commissioning a trade route from a merchant tributary need it. The destination advisor works with distribution routes.
- Replaces the whole vanilla `gui/window_trade_route_planner.gui` file. Every change is marked `[TRA]`.
- Redefines three vanilla interface types: `trade_market_distribution_card` (from `gui/map_icon_layer.gui`) in `gui/00_tra_map_types.gui`, and `vbox_trade_good_list_picker` and `button_interaction_trade_good_balance` (from `gui/interaction_templates.gui`) in `gui/00_tra_commission_types.gui`. Because these files load first, the game uses the mod's version and writes three `already registered` warnings to `gui_warnings.log`. This is expected.
- Not compatible without a patch with other mods that change the trade route planner, the market cards of the map or the commission window, for example **Rise and Fall**, nor with total conversions that rework the interface. With both enabled, only one version of each window works.
- Game patches that change the trade route planner may require an update of the mod.
- It adds script files, so the game checksum changes and achievements are not available, as with most mods.
- Can be added to an existing save and removed at any time. It only stores a few temporary variables on your character while the highlights are shown.

## Reporting bugs

Please open an [issue](../../issues/new/choose) using the **Bug report** template. To be able to fix the problem we need:

1. **The `error.log` file** from the session where the problem happened:
   - **Windows:** `Documents/Paradox Interactive/Crusader Kings III/logs/error.log`
   - **Linux:** `~/.local/share/Paradox Interactive/Crusader Kings III/logs/error.log`
   - **macOS:** `~/Documents/Paradox Interactive/Crusader Kings III/logs/error.log`

   The log is overwritten every time the game starts, so copy it right after the problem happens, before launching the game again. Ideally, reproduce the problem in a session with **only Trade Route Advisor enabled**.
2. **The game version** (shown in the main menu, for example 1.21.1) and **the mod version**.
3. **Your active DLCs** and **your full mod list in load order**.
4. **Your government and highest title**, which window you were using, the start market and the markets involved.
5. **Screenshots** of the planner or the map, if possible.

## Credits

Idea and testing by Sourenics. Showing the vanilla **Best trades** panel outside debug mode is the idea of [Show Best Trade Routes](https://steamcommunity.com/sharedfiles/filedetails/?id=3847229738) by repmmil.

## License

**Trade Route Advisor** © 2026 Sourenics, licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

Forks, translations and alternative versions are welcome, provided that you:

- **Credit the original author** (Sourenics) and link to this repository.
- **Indicate the changes** you made.
- **Release your version under the same license** (CC BY-SA 4.0).

### Paradox Interactive content

Crusader Kings III and its content are © Paradox Interactive AB and are **not** covered by this license. This includes `gui/window_trade_route_planner.gui` and the interface types in `gui/00_tra_map_types.gui` and `gui/00_tra_commission_types.gui`, which are copies of vanilla interface files with changes by this mod. This project is an unofficial fan-made mod, not affiliated with or endorsed by Paradox Interactive. Like every CK3 mod, it must be distributed free of charge.
