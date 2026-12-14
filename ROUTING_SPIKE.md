# GetLost routing spike

Status checked: 2026-12-14

## What the preview does

The route planner selects exact existing map records for From, up to six via stops, and To. Suggestions include the area and pin ID, which makes duplicate names distinguishable. Map picking can only select an existing rendered pin. Reordering or changing a stop invalidates the calculated route so the user must recalculate it.

Each leg uses an A* search over the available rasterized road mask. A leg with no connected mask path gets an explicit gap message and no connector line. The preview deliberately makes no GPS, ETA, street-name, turn, entrance, or bridge-access claim. The line is a road-grid approximation, not validated turn-by-turn navigation.

Saved routes use versioned browser storage and keep the route name plus ordered pin IDs; geometry is recomputed when opened. Share links use a versioned URL fragment with ordered pin IDs only. The link is portable but does not sync live edits or local saved routes between devices.

## Road data and limits

The map and road network are sourced from [Open GTA 6 Map](https://github.com/fbritoferreira/gta6), whose repository identifies its data as CC BY 4.0. The roads feed used by this preview is `data/roads.json`, served at `https://fbritoferreira.github.io/gta6/data/roads.json`. The checked feed contains 6,337 LineString features with a single `kind` property. It has no street names, directionality, bridge/grade separation, junction topology, traffic rules, or verified destination entrances.

Because the feed is line geometry without a trustworthy connected graph, the preview rasterizes it into a road mask and routes over connected cells. This can produce short-cut ambiguities at close parallel roads and does not establish whether two crossing lines connect at grade. Long water crossings and islands can fail even when the game has a bridge or boat route. No path therefore means “not connected in this dataset,” not “impossible in game.”

The UI check found a local route from Stock 305 (Vice City) to Vice Regal (Washington Beach). A four-pin route with two intermediate pins also calculated and reordered. Vice Regal to Meteorite Fragment `meteorite-007` (Hamlet) correctly returned no mapped-road path and drew no false line.

## Next routing-data step

For reliable turn instructions, replace raster-only routing with a graph built from road-segment endpoints and validated junctions. Preserve each source segment ID and kind, snap endpoints only within a documented tolerance, and retain disconnected crossings unless a source or in-game check confirms a connection. Add separately sourced attributes for bridges, interchanges, one-way access, and entrances; keep evidence and confidence beside each manual correction. Validate difficult junctions and landmark access in game before enabling spoken or numbered turn steps.

Until that graph and its access metadata exist, the product should continue to label this output as a mapped-road preview and identify disconnected legs plainly.
