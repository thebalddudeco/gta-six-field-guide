# GetLost routing status

Status checked: 2026-12-27

## Current preview behavior

The route planner selects exact existing map records for From, up to six via stops, and To. Suggestions include the area and pin ID, which makes duplicate names distinguishable. Changing a stop clears the previous route so it must be recalculated.

Each leg now searches a graph made from the source road LineStrings. Consecutive coordinates stay connected along their original geometry; only matching line endpoints are joined across features. The path is drawn from those source coordinates, so it follows bends instead of cutting across raster cells. Rail features remain separate from the road feed, are hidden by default, and can be toggled with the Rail chip or the map legend checkbox. The toggle is saved in browser storage.

A missing path means the available road geometry did not connect the selected pins. The app draws no connector for a failed leg. The graph is still geometry-derived, not a verified game navigation graph, and a matching endpoint is not proof that a bridge, interchange, or grade-separated crossing is driveable. Pin-to-road approaches and destination entrances are not validated.

## Road data and limits

The map and road network are sourced from [Open GTA 6 Map](https://github.com/fbritoferreira/gta6), whose repository identifies its data as CC BY 4.0. The roads feed used by this preview is `data/roads.json`, served at `https://fbritoferreira.github.io/gta6/data/roads.json`. The previously checked feed contains 6,337 LineString features with a single `kind` property. It has no street names, directionality, bridge/grade-separation metadata, traffic rules, or verified destination entrances. Numbered route shields are loaded from a separate route-reference feed and shown when a nearby reference is available.

Because the source has no authoritative topology, the endpoint-only joins deliberately leave many line crossings disconnected. This avoids the raster mask's broad false joins, but can also leave real intersections disconnected when the feed does not split lines at junctions. One-way roads and bridge access cannot be inferred. Turn cues are generated only at graph nodes with three or more connected edges; their left/right direction is geometric, and they do not name a street unless a numbered route reference is available.

The updated route engine and rail visibility behavior have not been runtime-validated in this turn. Before treating routes as dependable navigation, check a bridge, an interchange, a dense city junction, and a swamp road in the live app, then compare those paths with the game.

## Next routing-data step

For dependable turn-by-turn directions, obtain or construct a validated road graph with segment IDs, junction connections, bridge and interchange connectivity, one-way/access rules, road names, and destination entrances. Keep evidence and confidence beside manual corrections. Until those data exist, label the output as a mapped-road preview and identify disconnected legs plainly.
