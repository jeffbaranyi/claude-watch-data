# claude-watch-data

Disruptive events worldwide, US road conditions and ski resort cameras. All tables except `ski_cameras` are refreshed about once an hour. Each table comes as CSV, JSON and GeoJSON at an address that never changes.

## Maps

- Global watch: https://jeffbaranyi.github.io/claude-watch-data/watch-map/
- Road closures: https://jeffbaranyi.github.io/claude-watch-data/road-closures-map/
- Traffic cameras and message signs: https://jeffbaranyi.github.io/claude-watch-data/cameras-map/

## Tables

Address pattern: `https://raw.githubusercontent.com/jeffbaranyi/claude-watch-data/main/<table>.<csv|json|geojson>`

| Table | Contents |
| --- | --- |
| `global_watch` | Severe weather, disasters, conflict, protests, major incidents and other disruptions worldwide |
| `disruptive_weather` | Large disruptive weather in the United States only |
| `road_closures` | Full road closures due to weather, crashes, hazards or other short-term events, from state transportation departments |
| `incidents` | Current traffic incidents and traveler alerts from 28 state DOT feeds: crashes, stopped vehicles, hazards, weather. No planned road work |
| `road_conditions` | Winter and other driving conditions by road segment, from state transportation departments. These are lines: `line_wkt` in the CSV, `geometry` in the JSON and GeoJSON |
| `chain_controls` | California chain control checkpoints from Caltrans, with the current requirement at each. `active` says whether one is in effect |
| `traffic_cameras` | Traffic camera locations, with the address of the updating picture or video |
| `message_signs` | Location and current message of electronic highway signs |
| `ski_cameras` | Cameras at US ski resorts, with the address of the picture or video. Not refreshed hourly |

Coordinates are decimal degrees (WGS 84). Times ending in `Z` are UTC. An empty field means the source gave no value.

## How fresh is it?

`status.json` gives, for each table, when its data was gathered (`updated`), the number of rows, and `held` if the newest copy failed a check and the previous good copy was kept. Compare `updated` with the current time before relying on a table. GitHub can serve a cached copy for about five minutes.

`traffic_cameras` changes little, so its files are replaced only when something other than a picture time changes.

`ski_cameras` has no refresh schedule. Its `status` column describes each camera at the time given in `status.json`, not now.

## Limits

- This is an automated, unofficial collection. Do not use it for life-safety decisions. Check the linked source.
- Some states and countries have partial data or none. `road_closures_coverage.json`, `incidents_coverage.json`, `road_conditions_coverage.json` and `cameras_signs_coverage.json` give the state-by-state detail. A place with no rows is not necessarily clear.
- Many event points are approximate: a spot inside a warned area, or the town or site the source names. In `ski_cameras`, `location_type` and `located_by` say how each point was placed; many are the middle of the ski area, not the camera.

## Credits

`ski_cameras`: Lift and place locations © OpenStreetMap contributors, via OpenSkiMap (ODbL).
