# Roadsight maps

Extra offline map files for the Roadsight Android app (a personal GPS app built on OsmAnd). The app downloads
them itself from this repo's releases. They fill gaps in OpenStreetMap: businesses, house numbers and buildings.

Each release has the files plus `michigan-extras.json`, which lists every file's size and SHA-256 checksum.

| File | What it is | Source | License |
|---|---|---|---|
| `Roadsight_michigan_places.obf` | About 380,000 businesses and places, searchable | Overture Maps Places | CDLA-Permissive 2.0 / Apache 2.0 / CC0, per source |
| `Roadsight_place_icons_close.obf`, `Roadsight_place_icons_always.obf` | Map icons for those places | Overture Maps Places | Same as above |
| `Roadsight_michigan_addresses.obf` | House-number ranges for every Michigan street | US Census Bureau TIGER/Line 2025 (ADDRFEAT) | Public domain |
| `Roadsight_michigan_buildings.obf` | Building outlines missing from OpenStreetMap | Overture Maps Buildings | ODbL 1.0 |

## Credits

- Places and buildings: © Overture Maps Foundation, https://overturemaps.org. They include data from Meta,
  Microsoft, Foursquare, AllThePlaces, BrightQuery and OpenStreetMap contributors.
- Addresses: US Census Bureau TIGER/Line Shapefiles.
- Built into OsmAnd's `.obf` format with OsmAnd Map Creator.

The building outlines are a derived database under the Open Database License (ODbL 1.0):
https://opendatacommons.org/licenses/odbl/1-0/. They are offered here under the same license.

The files are converted with the scripts in the Roadsight source (`roadsight-data/`). Places that
OpenStreetMap already has are left out, as are buildings that came from OpenStreetMap.
