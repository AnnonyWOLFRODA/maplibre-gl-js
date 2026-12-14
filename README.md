# Globe GeoJSON reproduction

Copy index.html and cap.geojson next to the dist directory of a built
MapLibre GL JS checkout. Serve that directory with
`python3 -m http.server 8765 --bind 127.0.0.1`.

Open http://127.0.0.1:8765/index.html for default tiling.
On the draft branch, add ?polar to opt in. No basemap or credentials are required.
The blue inlet should stop at 87°S. The meridian is an explicit polygon edge.

The PNGs compare upstream b07209f (main) and the proposed change (fix).
South is the supplied fixture. North mirrors it. Near shows a polygon between
86°S and 89°S. Hole shows an interior ring beyond the Mercator cutoff.
