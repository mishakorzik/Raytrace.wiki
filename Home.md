# Welcome to Raytrace

Welcome! Thanks for stopping by. **Raytrace** is packet-level anti-ESP / anti-freecam protection
for Paper and Folia: it hides terrain, ores, entities, and hidden activity from clients until a
player can legitimately see them.

This documentation has two pages:

- [**API**](API) - how other plugins can query per-player visibility, reveal terrain, and
  reset a player through the `RaytraceAPI`.
- [**Grids**](Grids) - how the block and entity grids work: cells, rays, scans, budgets, and
  the trade-offs between CPU cost and precision.

Start with whichever page matches what you want to do: integrate Raytrace into your plugin, or
understand and tune its protection.