# CityGo city timetables

Timetables the CityGo app downloads when you pick a city (Chennai is built into the app).
Each city has `cities/<id>/rail.json` (metro, suburban rail) and `bus.json`, built by
`scripts/build-city.mjs` in the CityGo app from the community feeds at
https://github.com/reclaimchennai/India_GTFS.

Data: reclaim.city India_GTFS contributors and the operators' published feeds, under the
Open Database License (ODbL) unless the source feed states otherwise. See that repository for each feed's source and licence.
