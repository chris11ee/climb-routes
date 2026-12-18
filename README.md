# Climb routes

52 famous cycling climbs as ride routes, 23 of them also as a loop back to their start on real roads. Each file gives the road's height, bends, surface, width and sidewalks every few metres, and the streets that meet it, built from OpenStreetMap and public terrain models. They were made for indoor virtual rides on a smart trainer.

## Licence

This database is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/); the full text is in [LICENSE](LICENSE). It contains information from OpenStreetMap, which is made available under the ODbL.

You may copy, share and adapt it, commercially too, as long as you:
- **credit** OpenStreetMap contributors and the height sources below, and
- **share alike**: an adapted version that you make public must be offered under the ODbL too.

### Credits

- Roads, surfaces, widths, sidewalks and side streets, and the Muur van Geraardsbergen's buildings and land cover: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0.
- Routing: [OSRM](https://project-osrm.org/) on routing.openstreetmap.de, run by FOSSGIS. Road details: the [Overpass API](https://overpass-api.de/).
- Heights:
  - Flanders: Digitaal Hoogtemodel Vlaanderen II, DTM 1 m. Bron: Digitaal Vlaanderen ([Modellicentie voor gratis hergebruik v1.0](https://www.vlaanderen.be/digitaal-vlaanderen/onze-diensten-en-platformen/open-data/voorwaarden-voor-het-hergebruik-van-overheidsinformatie/modellicentie-gratis-hergebruik)).
  - Wallonia: Relief de la Wallonie, Modèle Numérique de Terrain 2021-2022 (0.5 m), © SPW 2021-2022, Service public de Wallonie.
  - The Netherlands: Actueel Hoogtebestand Nederland (AHN), from PDOK ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)).
  - France: IGN LiDAR HD ([Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/)).
  - Italy and Spain: contains modified Copernicus EU-DEM data, produced with funding by the European Union; SRTM (NASA) where EU-DEM has no value.

Each file's `attribution` field names its own sources.

## The climbs

Each route starts a little before the foot of the climb and ends at its top or a little after it. The climb itself is the file's timed segment (see `segments` below). Where the router found a good way back (see "How they were made"), `<id>_loop.ride.json` is the same climb followed by a way back to its start on real roads, to ride lap after lap.

| Climb | File | Route length | Loop | Heights from |
|---|---|---|---|---|
| Alpe d'Huez | [alpe_d_huez.ride.json](routes/alpe_d_huez.ride.json) | 14.4 km | — | IGN LiDAR HD (France) |
| Bemelerberg | [bemelerberg.ride.json](routes/bemelerberg.ride.json) | 1.5 km | — | AHN (Netherlands) |
| Berendries | [berendries.ride.json](routes/berendries.ride.json) | 1.3 km | [6.8 km](routes/berendries_loop.ride.json) | DHMV II (Flanders) |
| Bosberg | [bosberg.ride.json](routes/bosberg.ride.json) | 1.4 km | [6.2 km](routes/bosberg_loop.ride.json) | DHMV II (Flanders) |
| Capo Berta | [capo_berta.ride.json](routes/capo_berta.ride.json) | 2.3 km | — | EU-DEM 25 m |
| Cauberg | [cauberg.ride.json](routes/cauberg.ride.json) | 1.9 km | [7.6 km](routes/cauberg_loop.ride.json) | AHN (Netherlands) |
| Côte de Cherave | [cherave.ride.json](routes/cherave.ride.json) | 1.7 km | — | SPW MNT 2021-2022 (Wallonia) |
| Cipressa | [cipressa.ride.json](routes/cipressa.ride.json) | 6.0 km | — | EU-DEM 25 m |
| Civiglio | [civiglio.ride.json](routes/civiglio.ride.json) | 4.5 km | — | EU-DEM 25 m |
| Col du Rosier | [col_du_rosier.ride.json](routes/col_du_rosier.ride.json) | 5.5 km | — | SPW MNT 2021-2022 (Wallonia) |
| Côte de Desnié | [desnie.ride.json](routes/desnie.ride.json) | 2.0 km | — | SPW MNT 2021-2022 (Wallonia) |
| Edelareberg | [edelareberg.ride.json](routes/edelareberg.ride.json) | 1.8 km | [6.7 km](routes/edelareberg_loop.ride.json) | DHMV II (Flanders) |
| Eikenberg | [eikenberg.ride.json](routes/eikenberg.ride.json) | 1.6 km | — | DHMV II (Flanders) |
| Côte d'Ereffe | [ereffe.ride.json](routes/ereffe.ride.json) | 2.6 km | — | SPW MNT 2021-2022 (Wallonia) |
| Eyserbosweg | [eyserbosweg.ride.json](routes/eyserbosweg.ride.json) | 1.5 km | [6.4 km](routes/eyserbosweg_loop.ride.json) | AHN (Netherlands) |
| Côte de la Ferme Libert | [ferme_libert.ride.json](routes/ferme_libert.ride.json) | 1.6 km | — | SPW MNT 2021-2022 (Wallonia) |
| Madonna del Ghisallo | [ghisallo.ride.json](routes/ghisallo.ride.json) | 11.3 km | — | EU-DEM 25 m |
| Gulperberg | [gulperberg.ride.json](routes/gulperberg.ride.json) | 1.5 km | [6.4 km](routes/gulperberg_loop.ride.json) | DHMV II (Flanders) |
| Côte de la Haute-Levée | [haute_levee.ride.json](routes/haute_levee.ride.json) | 4.0 km | — | SPW MNT 2021-2022 (Wallonia) |
| Jaizkibel | [jaizkibel.ride.json](routes/jaizkibel.ride.json) | 8.5 km | — | EU-DEM 25 m |
| Kanarieberg | [kanarieberg.ride.json](routes/kanarieberg.ride.json) | 1.5 km | — | DHMV II (Flanders) |
| Karnemelkbeekstraat | [karnemelkbeekstraat.ride.json](routes/karnemelkbeekstraat.ride.json) | 1.9 km | — | DHMV II (Flanders) |
| Kemmelberg | [kemmelberg.ride.json](routes/kemmelberg.ride.json) | 1.0 km | [4.1 km](routes/kemmelberg_loop.ride.json) | DHMV II (Flanders) |
| Kemmelberg (Ossuaire) | [kemmelberg_ossuaire.ride.json](routes/kemmelberg_ossuaire.ride.json) | 1.2 km | [4.0 km](routes/kemmelberg_ossuaire_loop.ride.json) | DHMV II (Flanders) |
| Keutenberg | [keutenberg.ride.json](routes/keutenberg.ride.json) | 2.1 km | — | AHN (Netherlands) |
| Koppenberg | [koppenberg.ride.json](routes/koppenberg.ride.json) | 1.3 km | — | DHMV II (Flanders) |
| Kortekeer | [kortekeer.ride.json](routes/kortekeer.ride.json) | 1.4 km | [6.5 km](routes/kortekeer_loop.ride.json) | DHMV II (Flanders) |
| Kruisberg | [kruisberg.ride.json](routes/kruisberg.ride.json) | 2.3 km | [5.8 km](routes/kruisberg_loop.ride.json) | DHMV II (Flanders) |
| Côte de la Redoute | [la_redoute.ride.json](routes/la_redoute.ride.json) | 2.0 km | — | SPW MNT 2021-2022 (Wallonia) |
| Leberg | [leberg.ride.json](routes/leberg.ride.json) | 1.3 km | [4.1 km](routes/leberg_loop.ride.json) | DHMV II (Flanders) |
| Molenberg | [molenberg.ride.json](routes/molenberg.ride.json) | 0.9 km | [3.8 km](routes/molenberg_loop.ride.json) | DHMV II (Flanders) |
| Monteberg | [monteberg.ride.json](routes/monteberg.ride.json) | 1.4 km | — | DHMV II (Flanders) |
| Mur de Huy | [mur_de_huy.ride.json](routes/mur_de_huy.ride.json) | 1.7 km | — | SPW MNT 2021-2022 (Wallonia) |
| Muro di Sormano | [muro_di_sormano.ride.json](routes/muro_di_sormano.ride.json) | 2.1 km | — | EU-DEM 25 m |
| Muur van Geraardsbergen | [muur_van_geraardsbergen.ride.json](routes/muur_van_geraardsbergen.ride.json) | 1.4 km | [2.9 km](routes/muur_van_geraardsbergen_loop.ride.json) | DHMV II (Flanders) |
| Nokereberg | [nokereberg.ride.json](routes/nokereberg.ride.json) | 0.8 km | [4.5 km](routes/nokereberg_loop.ride.json) | DHMV II (Flanders) |
| Oude Kwaremont | [oude_kwaremont.ride.json](routes/oude_kwaremont.ride.json) | 2.6 km | [7.6 km](routes/oude_kwaremont_loop.ride.json) | DHMV II (Flanders) |
| Paterberg | [paterberg.ride.json](routes/paterberg.ride.json) | 0.8 km | [2.7 km](routes/paterberg_loop.ride.json) | DHMV II (Flanders) |
| Poggio di Sanremo | [poggio.ride.json](routes/poggio.ride.json) | 4.1 km | — | EU-DEM 25 m |
| Côte de la Roche-aux-Faucons | [roche_aux_faucons.ride.json](routes/roche_aux_faucons.ride.json) | 1.7 km | [4.4 km](routes/roche_aux_faucons_loop.ride.json) | SPW MNT 2021-2022 (Wallonia) |
| Côte de Saint-Nicolas | [saint_nicolas.ride.json](routes/saint_nicolas.ride.json) | 1.6 km | [3.5 km](routes/saint_nicolas_loop.ride.json) | SPW MNT 2021-2022 (Wallonia) |
| San Fermo della Battaglia | [san_fermo.ride.json](routes/san_fermo.ride.json) | 3.1 km | — | EU-DEM 25 m |
| Steenbeekdries | [steenbeekdries.ride.json](routes/steenbeekdries.ride.json) | 1.1 km | [2.5 km](routes/steenbeekdries_loop.ride.json) | DHMV II (Flanders) |
| Côte de Stockeu | [stockeu.ride.json](routes/stockeu.ride.json) | 1.4 km | — | SPW MNT 2021-2022 (Wallonia) |
| Taaienberg | [taaienberg.ride.json](routes/taaienberg.ride.json) | 0.9 km | [5.8 km](routes/taaienberg_loop.ride.json) | DHMV II (Flanders) |
| Tenbosse | [tenbosse.ride.json](routes/tenbosse.ride.json) | 0.8 km | [2.6 km](routes/tenbosse_loop.ride.json) | DHMV II (Flanders) |
| Tiegemberg | [tiegemberg.ride.json](routes/tiegemberg.ride.json) | 1.3 km | — | DHMV II (Flanders) |
| Valkenberg | [valkenberg.ride.json](routes/valkenberg.ride.json) | 0.9 km | [4.5 km](routes/valkenberg_loop.ride.json) | DHMV II (Flanders) |
| Mont Ventoux (Bédoin) | [ventoux_bedoin.ride.json](routes/ventoux_bedoin.ride.json) | 21.5 km | — | IGN LiDAR HD (France) |
| Mont Ventoux (Malaucène) | [ventoux_malaucene.ride.json](routes/ventoux_malaucene.ride.json) | 21.5 km | — | IGN LiDAR HD (France) |
| Côte de Wanne | [wanne.ride.json](routes/wanne.ride.json) | 4.6 km | — | SPW MNT 2021-2022 (Wallonia) |
| Wolvenberg | [wolvenberg.ride.json](routes/wolvenberg.ride.json) | 1.0 km | [5.2 km](routes/wolvenberg_loop.ride.json) | DHMV II (Flanders) |

## File format

Each `<id>.ride.json` and `<id>_loop.ride.json` file holds one route as JSON:

| Field | Meaning |
|---|---|
| `format_version` | `1` |
| `id`, `name` | the file's id and the climb's name |
| `source` | `osm` |
| `attribution` | the credit for this file's data |
| `loop` | `false` on a climb, which runs from a start to a finish; `true` on a loop, which ends where it starts, at the same height |
| `total_length_m` | the route's length in metres |
| `scenery_seed` | a seed for made-up roadside scenery |
| `points` | every 5 m: `distance_m` from the start, `altitude_m`, and `curvature_per_m` (1 / bend radius in metres; positive turns right) |
| `road_sections` | stretches that cover the route from start to end without gaps: `start_m`, `end_m`, `surface` (`asphalt`, `cobbles` or `paving_stones`), `width_m` and `sidewalk` (`none`, `left`, `right` or `both`, seen riding along; a side without one has only a gutter) |
| `side_roads` | the streets that meet the road, each drawn a little way: `at_m` (where it leaves the road's centre line), `width_m`, `surface` (as a section's), and `points` from the junction outward, each `ahead_m` and `left_m` (along the road's heading at `at_m`, and to its left) and `altitude_m` |
| `segments` | the climb, from its foot to its top: `start_m`, `end_m`, `name`, and its ends on the map, `start_lat`, `start_lon`, `end_lat`, `end_lon` (WGS84 degrees) |
| `land` | the Koppenberg and the Muur van Geraardsbergen only: the ground around the road, and on the Muur its scenery, described below |

The road is stored as distance, height and bend, not as map coordinates. A line rebuilt from the bends strays from the real road, by up to tens of metres over a climb.

`land` holds two height grids in the route's own frame: x runs along the road's heading at its start and y to its left, in metres from the start, with the road drawn by adding up its bends. `near` is every 4 m, out to about 150 m beyond the road; `far` is every 50 m, out to 6 km. Each grid has `x0_m`, `y0_m` (its first node), `step_m` and `nx`, the nodes in a row along x. Its `heights` are base64 of little-endian unsigned 16-bit values, row after row along y; each value v means `base_m + v × scale_m` metres, and 65535 means no data. The land is Digitaal Hoogtemodel Vlaanderen II, and EU-DEM beyond Flanders. Since the drawn road strays from the real one, the land near each stretch of road is the land beside that stretch on the real map.

On the Muur, `land` also holds the scenery OpenStreetMap maps around the road, on the same frame, with positions to the decimetre:
- `cover`: one byte per `near` node, in the order of its heights, base64: 0 unknown, 1 wood, 2 scrub, 3 farmland, 4 grass, 5 park, 6 orchard, 7 residential, 8 built-up, 9 water, 10 paved.
- `buildings`: parallel lists `x_m`, `y_m` (the centre), `length_m`, `width_m`, `angle_deg` (of the length, from x toward y) and `levels`.
- `lines`: each a `kind` (`hedge`, `wall`, `fence` or `tree_row`) and `points_m` (x, y, x, y…).
- `trees`: lists `x_m` and `y_m`.

## How they were made

- **The road**: the OSRM bike route on OpenStreetMap through hand-placed points, with via points where the router would leave the climb. Where the bike route takes a path or a track instead of the road, the car route is used. Distances are measured on the WGS84 ellipsoid.
- **Surface and width**: from the OpenStreetMap way under each piece of the road. `sett`, `cobblestone` and `unhewn_cobblestone` become cobbles, `paving_stones` stays paving stones and the rest is asphalt. A way without a `width` tag keeps its street's width so far, or else gets a guess by road class: 3.5 m for unclassified roads, 5 m for residential streets, 6 m for the others.
- **Height**: from the first terrain model that covers the whole road (Flanders, Wallonia, the Netherlands, France, then EU-DEM), smoothed along it: over 3 m on the 0.5 to 1 m models, 5 m in France and 75 m on EU-DEM. In Flanders and the Netherlands it is the lowest ground within 2 m of the mapped line, since the line can sit on the bank of a sunken lane.
- **Bridges and tunnels**: terrain models give the ground under a bridge or over a tunnel, so the road runs straight from end to end. Bridges are often mapped too short, so each end moves out, up to 30 m, while the ground beyond still changes by more than 0.3 m a metre.
- **Bends**: the road's heading is smoothed over 8 m, and no bend is tighter than a 10 m radius.
- **Sidewalks**: from the way's `sidewalk`, `sidewalk:left`, `sidewalk:right` and `sidewalk:both` tags (`yes` or `separate` is one, `no` or `none` none), and from `footway=sidewalk` ways mapped 1.5 to 10 m beside the road and running along it. Without either, none: most Flemish climbs are narrow lanes with only a gutter. Runs under 10 m are dropped.
- **Side streets**: every way of a street kind (trunk roads down to service roads, not parking aisles or driveways; tracks and pedestrian streets too) with a node within 1 m of the road. Each is followed out up to 60 m, and cut short before it comes near another stretch of the road; stubs of 8 m or less are dropped. Its height comes from the same terrain model, smoothed and shifted to meet the road's height at the junction; its width from its `width` tag, else a guess by class.
- **Loops**: the shortest way back from the climb's end to its start that the router offers (its own alternatives, then routes through via points to either side) that leaves the climb's road, doesn't double back on itself or make a U-turn, closes within 2 % of its length (50 m at least) and doesn't cross itself when drawn from its bends, and is at most three times as long as the climb, 6 to 25 km. Its heading is smoothed across the join, and the last 100 m take up any height difference. 29 climbs have none.
- **Scenery** (the Muur): each `near` node's cover is the smallest mapped area around it (land use, natural, leisure, parking, squares, riverbanks); streets pave the nodes near them. Buildings are the smallest rectangle around their outline, with `building:levels` or a guess by kind.

## Known limits

- Widths without a `width` tag are guesses, so all the Koppenberg's widths are guesses.
- Sidewalks are only where OpenStreetMap maps them.
- Hairpins tighter than a 10 m radius are drawn wider.
- On EU-DEM climbs (Italy and Spain), the 25 m cells include treetops and roofs. Average grades are right, but the steepest grades come out several points too high.
- The data comes with no warranty of any kind.

A wrong surface, width or road is best fixed on OpenStreetMap itself: <https://www.openstreetmap.org/fixthemap>.
