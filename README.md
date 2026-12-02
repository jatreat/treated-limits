# treated-limits

Speed limits by map tile for the Treated EV app.

Every US road with a posted limit in OpenStreetMap (all 50 states and DC), cut into
quarter-degree tiles. Made 2026-12-01.

- `t/<a>_<b>.json` covers latitude a/4 to (a+1)/4 and longitude b/4 to (b+1)/4.
- Each tile is `{"v":1,"l":[limit in mph],"r":[route ref],"p":[[lat, lon, dlat, dlon, ...]]}`,
  coordinates in 1e-5 degrees, the first pair whole and each later pair a step from the one before.
- `t/index.json` lists the tiles.

Data © OpenStreetMap contributors, available under the Open Database License (ODbL):
https://www.openstreetmap.org/copyright
