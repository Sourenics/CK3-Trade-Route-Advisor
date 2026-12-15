# Changelog

## 1.0.1

- Updated for game version 1.21.2, which redesigned the distribution route planner. The 1.0.0 planner used interface functions that 1.21.2 removed, so its route needs panel failed to load and `error.log` filled with `TradeRoutePlanner.GetRouteNeeds` errors.
- The planner window is now the 1.21.2 one, with the game's new **Results** and **Needs** tabs. The mod's changes are the same as before: the **Evaluate destinations** row, now under those tabs, the **Best trades** panel outside debug mode, and clearing the highlights when the planner closes.

## 1.0.0

- First release.
- **Destination advisor** in the distribution route planner: an **Evaluate destinations** button colours the markets of your realm by how much a distribution route from the start market would move both ways (green best, pale green useful, blue start market, amber already on one of your routes). A badge on each coloured market explains why.
- **Commission window:** your realm's six biggest unmet needs in the selected market, and a green glow on the goods the merchant can bring that the market lacks.
- **Best trades** panel shown outside debug mode when republics and merchants plan a profit route (idea of Show Best Trade Routes by repmmil).
- Texts in English and Spanish; other game languages use English.
