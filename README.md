# Roadsight maps

Extra offline map files for the Roadsight Android app (a personal GPS app built on OsmAnd). The app downloads
them itself from this repo's releases. They fill gaps in OpenStreetMap: businesses, house numbers and buildings.

States: all 48 states of the continental US plus Washington, DC (Michigan in release `michigan-2026-12`, the rest
in `extras-2026-12`). Each state has a `<state>-extras.json` file that lists every file's size and SHA-256
checksum, and `states.json` lists every state the app offers; the latest release carries all of them.

| File | What it is | Source | License |
|---|---|---|---|
| `Roadsight_michigan_places.obf` | About 380,000 businesses and places, searchable | Overture Maps Places | CDLA-Permissive 2.0 / Apache 2.0 / CC0, per source |
| `Roadsight_place_icons_close.obf`, `Roadsight_place_icons_always.obf` | Map icons for those places | Overture Maps Places | Same as above |
| `Roadsight_michigan_addresses.obf` | House-number ranges for every Michigan street | US Census Bureau TIGER/Line 2025 (ADDRFEAT) | Public domain |
| `Roadsight_michigan_buildings.obf` | Building outlines missing from OpenStreetMap | Overture Maps Buildings | ODbL 1.0 |

The other states use the same files with their own name (`Roadsight_ohio_places.obf`,
`Roadsight_ohio_place_icons_close.obf`, `Roadsight_ohio_addresses.obf`, `Roadsight_ohio_buildings.obf`, ...).
Big states' building outlines come in several files (`Roadsight_texas_buildings_2.obf`). Their building outlines are trimmed to the state's border (US Census cartographic boundary, public domain).

## Credits

- Places and buildings: © Overture Maps Foundation, https://overturemaps.org. They include data from Meta,
  Microsoft, Foursquare, AllThePlaces, BrightQuery and OpenStreetMap contributors.
- Addresses: US Census Bureau TIGER/Line Shapefiles.
- Built into OsmAnd's `.obf` format with OsmAnd Map Creator.

The building outlines are a derived database under the Open Database License (ODbL 1.0):
https://opendatacommons.org/licenses/odbl/1-0/. They are offered here under the same license.

The files are converted with the scripts in the Roadsight source (`roadsight-data/`). Places that
OpenStreetMap already has are left out, as are buildings that came from OpenStreetMap.
