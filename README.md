Regional downloads for standalone DOOM Watch road search and routing.

The first pack covers Ford Island, the bridge area, and the adjoining Pearl Harbor shoreline. Search for Ford Island, Pearl Harbor, Honolulu, or nearby ZIP 96818 in the Watch app. Road access follows the OpenStreetMap source. The pack has public driving coverage on the adjacent network. Some on-island roads are marked private, and the app can decline a driving route to those locations.

## Data and license

© OpenStreetMap contributors. The road pack and input extract are available under the Open Database License (ODbL). See https://www.openstreetmap.org/copyright.

- watch-road-regions.json is the download catalog.
- ford-island-roads.json is the Watch road pack.
- ford-island-source.osm.gz is the merged OpenStreetMap input extract used for the pack. The two inputs are OpenStreetMap API map extracts for [-157.970, 21.344, -157.925, 21.365] and [-157.970, 21.364, -157.925, 21.384], deduplicated by element type and ID, taking the highest version.

To reproduce the graph, decompress the input and use DOOM's tool/build_watch_road_pack.py from commit d79f217 with bounds -157.970 21.344 -157.925 21.384 and name Ford Island and Pearl Harbor.
