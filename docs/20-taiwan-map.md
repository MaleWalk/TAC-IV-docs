# Taiwan map

## What it does
The real Taiwan at true size (1 : 1). In the main menu choose **Map: Taiwan** and a city to start in. The made-up world is still there.

| | |
|---|---|
| Roads | 161,900 km in 5.75 million pieces: every road in OpenStreetMap, without parking lanes |
| Bridges and tunnels | 143,000 and 15,000 pieces, with real ramps and interchanges |
| Buildings | 568,000 real outlines, and 2.39 million filled in |
| Rivers | 3,158 pieces, with width from satellite pictures |
| Motorway signs | 1,250, with real exit numbers and names in Chinese and English |
| Power lines | 33,170 towers and poles, 32,634 spans of wire |
| Loading | about 5 seconds |
| Files | 96 MB |

## What is real and what is guessed

| Thing | Source |
|---|---|
| Land height | Real. One point every 32 m, smoothed between |
| What covers the land | Real, from satellite, in 16 m squares: trees, bushes, grass, fields, built-up, bare, snow, water, wetland, mangroves |
| Stony river beds | Real width, from satellite |
| Power lines | Real routes and towers. Tower and wire heights are usual values for each kind of line |
| Road and building positions | Real |
| Lanes, bridges, tunnels | Real where mapped, otherwise a usual value for that kind of road |
| **Road and bridge heights** | **Worked out.** The map data has none. Slopes are limited, and bridges are lifted over what they cross |
| Building height | Real where mapped (most are not), otherwise guessed from kind, size and how dense the city is |
| **Filled-in buildings** | **Guessed.** Placed along streets where satellites see a built-up area but nobody has drawn houses |
| Barriers, lights, pillars, noise walls | Placed by rule |
| Sea floor | By rule: shallow in the west, deep in the east |

Penghu, Green Island and Orchid Island are included. Kinmen and Matsu are outside the 524 km square.

## Scripts and shaders

| File | Job |
|---|---|
| `TaiwanMap.cs` | Loads the files. Height, climate and power line towers |
| `RealRoads.cs` (`CityJob`) | Finds everything to draw near the camera, on another thread, including towers and wires |
| `Towns.cs` | Shapes land under roads. `Deck` picks the right level on bridges and in tunnels |
| `Rivers.cs` | Cuts real rivers |
| `TownRenderer.cs`, `StructureMeshes.cs` | Draw bridges, pillars, barriers, rails, lamps, signs, tunnels, houses |
| `CityCull.compute` | Picks the buildings that can be seen, every frame, on the graphics card |
| `Lamps.shader`, `Lamps.hlsl` | Glow of street lamps, and their light on ground, houses, trees and grass |
| `Roads.hlsl` | `RealLines`: Taiwan road paint. `TunnelCut`: the hole in the land at a tunnel |
| `GameFlow.cs` | Map and city choice |
| `Tools/Taiwan/*.py` | Make the data files |

Data: `Assets/StreamingAssets/Taiwan`.

## How the highways are made
- Each direction is its own road, as in OpenStreetMap. Width = lanes × 3.65 m + shoulders.
- Paint follows Taiwan: yellow line on the left, white line on the right, 4 m dashes with 6 m gaps.
- A concrete barrier stands in the middle and on bridges. A steel rail stands on the right. Neither is placed where another road joins.
- Pillars stand every 38 m and move aside if a road is below.
- Slopes: 95 % of motorway pieces are 4 % or less.
- Signs stand at the exit, 1 km before and 2 km before.

## Street lamps at night
- `RealRoads.Lamps()` lists lamps near the camera. `TownRenderer` draws them.
- The glow can be seen to about 22 km. Far away fewer lamps are drawn, but those are brighter.
- Near the camera, lamps are sorted into squares of 32 m. `LampLight` adds up those in one square. This needs no Unity lights.
- The 10 nearest lamps are also real spot lights, so they light up vehicles and soldiers.
- Lamps stand on the pavement beside the road, never in the road.
- The made-up world has no street lamps.

## Power lines
- Six kinds, each with its own tower: 345 kV, 161 kV and 69 kV steel towers, steel tubes, street poles, and frames at substations.
- Towers stand on the ground, and beside roads instead of on them.
- The wires hang in a curve, high enough above the ground.
- Wires are drawn so thin lines never flicker (`Wires.shader`).

## Make the data again
Python with `numpy scipy numba rasterio osmium pillow`. Put the downloads in `dl/` beside the scripts:
- `taiwan.osm.pbf` from Geofabrik
- Copernicus DEM 30 m tiles, N21–N26 and E118–E122
- ESA WorldCover 2021 tiles, named `wc_*.tif`

```
python parse.py dl/taiwan.osm.pbf     # read OpenStreetMap
python heights.py                     # land and sea floor
python roads.py                       # road heights, bridges, barriers
python pack.py                        # write the game files
python cover.py dl . ../../Assets/StreamingAssets/Taiwan          # what covers the land
python riverbeds.py dl ../../Assets/StreamingAssets/Taiwan        # width of stony river beds (after pack.py)
python power.py dl/taiwan.osm.pbf h32.npy ../../Assets/StreamingAssets/Taiwan/power.bin   # power lines
```

`pack.py` writes into `Assets/StreamingAssets/Taiwan`. It uses the Windows font Microsoft JhengHei for the signs. `heights.py` leaves `h32.npy` and `sea.npy` in the folder; `cover.py` and `power.py` need them.

## Make another country
1. In `geo.py`, change the projection centre. The map is 524 km wide.
2. Change the tile list in `heights.py` and the sea rule.
3. Change place names in `GameFlow.Cities`.
4. Change `RealLines` in `Roads.hlsl` for that country's road paint.

## Use the parts elsewhere
```csharp
float h = TaiwanMap.Height(x, z, 2f);
bool onDeck = Towns.Deck(x, z, y, land, out float level);   // bridge or tunnel floor at height y
bool found = Solids.NearestRoad(here, 15000, out var map, out float heading);
```

## Tested
- Driving on two motorway viaducts, in the Hsuehshan Tunnel and in one more tunnel.
- All seven vehicles starting near different cities.
- Switching from the made-up world to Taiwan and back.

## Known problems
- 456 of 21,854 crossings still have less than 4.5 m of room.
- Some steep minor roads: up to 89 % in a few places.
- Every building is a box. Taipei 101 is a stack of boxes.
- Street markings inside junctions are missing: no crosswalks, arrows or scooter boxes.
- No railways, MRT, airports or harbour walls yet.
- Houses further than 22 km away (less in fog) are not drawn.
- Near the ground some small edges still shimmer.
- Native memory for the map is about 0.6 GB (calculated, not measured).

## Licences
- **Roads, buildings, rivers, names:** © OpenStreetMap contributors, Open Database License (ODbL). The packed files are a derived database under ODbL.
- **Heights:** produced using Copernicus WorldDEM-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA; all rights reserved.
- **Land cover:** © ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium (CC BY 4.0).

Keep these credits if you use the data. The game shows a short version in the main menu.
