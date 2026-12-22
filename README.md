# Aruba — OpenStreetMap places and cities

The named places and the cities of **Aruba** (AW), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 8,962 places in 1 part(s) of this repository
- 134 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 471 transport stops and 13 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **6 towns** and 127 smaller settlements, 134 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| San Nicolaas | city | 12.4309 | -69.8930 |
| Cura Cabai | town | 12.4428 | -69.9282 |
| Dakota | town | 12.5143 | -70.0213 |
| Oranjestad | town | 12.5201 | -70.0371 |
| San Nicolas | town | 12.4364 | -69.9090 |
| Santa Cruz | town | 12.5114 | -69.9804 |
| Wayaca | town | 12.5041 | -70.0031 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
