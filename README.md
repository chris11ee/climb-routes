# Climb routes

52 famous cycling climbs as ride routes. Each file gives the road's height, bends, surface and width every few metres, built from OpenStreetMap and public terrain models. They were made for indoor virtual rides on a smart trainer.

## Licence

This database is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/); the full text is in [LICENSE](LICENSE). It contains information from OpenStreetMap, which is made available under the ODbL.

You may copy, share and adapt it, commercially too, as long as you:
- **credit** OpenStreetMap contributors and the height sources below, and
- **share alike**: an adapted version that you make public must be offered under the ODbL too.

### Credits

- Roads, surfaces and widths: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0.
- Routing: [OSRM](https://project-osrm.org/) on routing.openstreetmap.de, run by FOSSGIS. Road details: the [Overpass API](https://overpass-api.de/).
- Heights:
  - Flanders: Digitaal Hoogtemodel Vlaanderen II, DTM 1 m. Bron: Digitaal Vlaanderen ([Modellicentie voor gratis hergebruik v1.0](https://www.vlaanderen.be/digitaal-vlaanderen/onze-diensten-en-platformen/open-data/voorwaarden-voor-het-hergebruik-van-overheidsinformatie/modellicentie-gratis-hergebruik)).
  - Wallonia: Relief de la Wallonie, Modèle Numérique de Terrain 2021-2022 (0.5 m), © SPW 2021-2022, Service public de Wallonie.
  - The Netherlands: Actueel Hoogtebestand Nederland (AHN), from PDOK ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)).
  - France: IGN LiDAR HD ([Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/)).
  - Italy and Spain: contains modified Copernicus EU-DEM data, produced with funding by the European Union; SRTM (NASA) where EU-DEM has no value.

Each file's `attribution` field names its own sources.

## The climbs

Each route starts a little before the foot of the climb and ends at its top or a little after it. The climb itself is the file's timed segment (see `segments` below).

| Climb | File | Route length | Heights from |
|---|---|---|---|
| Alpe d'Huez | [alpe_d_huez.ride.json](routes/alpe_d_huez.ride.json) | 14.4 km | IGN LiDAR HD (France) |
| Bemelerberg | [bemelerberg.ride.json](routes/bemelerberg.ride.json) | 1.5 km | AHN (Netherlands) |
| Berendries | [berendries.ride.json](routes/berendries.ride.json) | 1.3 km | DHMV II (Flanders) |
| Bosberg | [bosberg.ride.json](routes/bosberg.ride.json) | 1.4 km | DHMV II (Flanders) |
| Capo Berta | [capo_berta.ride.json](routes/capo_berta.ride.json) | 2.3 km | EU-DEM 25 m |
| Cauberg | [cauberg.ride.json](routes/cauberg.ride.json) | 1.9 km | AHN (Netherlands) |
| Côte de Cherave | [cherave.ride.json](routes/cherave.ride.json) | 1.7 km | SPW MNT 2021-2022 (Wallonia) |
| Cipressa | [cipressa.ride.json](routes/cipressa.ride.json) | 6.0 km | EU-DEM 25 m |
| Civiglio | [civiglio.ride.json](routes/civiglio.ride.json) | 4.5 km | EU-DEM 25 m |
| Col du Rosier | [col_du_rosier.ride.json](routes/col_du_rosier.ride.json) | 5.5 km | SPW MNT 2021-2022 (Wallonia) |
| Côte de Desnié | [desnie.ride.json](routes/desnie.ride.json) | 2.0 km | SPW MNT 2021-2022 (Wallonia) |
| Edelareberg | [edelareberg.ride.json](routes/edelareberg.ride.json) | 1.8 km | DHMV II (Flanders) |
| Eikenberg | [eikenberg.ride.json](routes/eikenberg.ride.json) | 1.6 km | DHMV II (Flanders) |
| Côte d'Ereffe | [ereffe.ride.json](routes/ereffe.ride.json) | 2.6 km | SPW MNT 2021-2022 (Wallonia) |
| Eyserbosweg | [eyserbosweg.ride.json](routes/eyserbosweg.ride.json) | 1.5 km | AHN (Netherlands) |
| Côte de la Ferme Libert | [ferme_libert.ride.json](routes/ferme_libert.ride.json) | 1.6 km | SPW MNT 2021-2022 (Wallonia) |
| Madonna del Ghisallo | [ghisallo.ride.json](routes/ghisallo.ride.json) | 11.3 km | EU-DEM 25 m |
| Gulperberg | [gulperberg.ride.json](routes/gulperberg.ride.json) | 1.5 km | DHMV II (Flanders) |
| Côte de la Haute-Levée | [haute_levee.ride.json](routes/haute_levee.ride.json) | 4.0 km | SPW MNT 2021-2022 (Wallonia) |
| Jaizkibel | [jaizkibel.ride.json](routes/jaizkibel.ride.json) | 8.5 km | EU-DEM 25 m |
| Kanarieberg | [kanarieberg.ride.json](routes/kanarieberg.ride.json) | 1.5 km | DHMV II (Flanders) |
| Karnemelkbeekstraat | [karnemelkbeekstraat.ride.json](routes/karnemelkbeekstraat.ride.json) | 1.9 km | DHMV II (Flanders) |
| Kemmelberg | [kemmelberg.ride.json](routes/kemmelberg.ride.json) | 1.0 km | DHMV II (Flanders) |
| Kemmelberg (Ossuaire) | [kemmelberg_ossuaire.ride.json](routes/kemmelberg_ossuaire.ride.json) | 1.2 km | DHMV II (Flanders) |
| Keutenberg | [keutenberg.ride.json](routes/keutenberg.ride.json) | 2.1 km | AHN (Netherlands) |
| Koppenberg | [koppenberg.ride.json](routes/koppenberg.ride.json) | 1.3 km | DHMV II (Flanders) |
| Kortekeer | [kortekeer.ride.json](routes/kortekeer.ride.json) | 1.4 km | DHMV II (Flanders) |
| Kruisberg | [kruisberg.ride.json](routes/kruisberg.ride.json) | 2.3 km | DHMV II (Flanders) |
| Côte de la Redoute | [la_redoute.ride.json](routes/la_redoute.ride.json) | 2.0 km | SPW MNT 2021-2022 (Wallonia) |
| Leberg | [leberg.ride.json](routes/leberg.ride.json) | 1.3 km | DHMV II (Flanders) |
| Molenberg | [molenberg.ride.json](routes/molenberg.ride.json) | 0.9 km | DHMV II (Flanders) |
| Monteberg | [monteberg.ride.json](routes/monteberg.ride.json) | 1.4 km | DHMV II (Flanders) |
| Mur de Huy | [mur_de_huy.ride.json](routes/mur_de_huy.ride.json) | 1.7 km | SPW MNT 2021-2022 (Wallonia) |
| Muro di Sormano | [muro_di_sormano.ride.json](routes/muro_di_sormano.ride.json) | 2.1 km | EU-DEM 25 m |
| Muur van Geraardsbergen | [muur_van_geraardsbergen.ride.json](routes/muur_van_geraardsbergen.ride.json) | 1.4 km | DHMV II (Flanders) |
| Nokereberg | [nokereberg.ride.json](routes/nokereberg.ride.json) | 0.8 km | DHMV II (Flanders) |
| Oude Kwaremont | [oude_kwaremont.ride.json](routes/oude_kwaremont.ride.json) | 2.6 km | DHMV II (Flanders) |
| Paterberg | [paterberg.ride.json](routes/paterberg.ride.json) | 0.8 km | DHMV II (Flanders) |
| Poggio di Sanremo | [poggio.ride.json](routes/poggio.ride.json) | 4.1 km | EU-DEM 25 m |
| Côte de la Roche-aux-Faucons | [roche_aux_faucons.ride.json](routes/roche_aux_faucons.ride.json) | 1.7 km | SPW MNT 2021-2022 (Wallonia) |
| Côte de Saint-Nicolas | [saint_nicolas.ride.json](routes/saint_nicolas.ride.json) | 1.6 km | SPW MNT 2021-2022 (Wallonia) |
| San Fermo della Battaglia | [san_fermo.ride.json](routes/san_fermo.ride.json) | 3.1 km | EU-DEM 25 m |
| Steenbeekdries | [steenbeekdries.ride.json](routes/steenbeekdries.ride.json) | 1.1 km | DHMV II (Flanders) |
| Côte de Stockeu | [stockeu.ride.json](routes/stockeu.ride.json) | 1.4 km | SPW MNT 2021-2022 (Wallonia) |
| Taaienberg | [taaienberg.ride.json](routes/taaienberg.ride.json) | 0.9 km | DHMV II (Flanders) |
| Tenbosse | [tenbosse.ride.json](routes/tenbosse.ride.json) | 0.8 km | DHMV II (Flanders) |
| Tiegemberg | [tiegemberg.ride.json](routes/tiegemberg.ride.json) | 1.3 km | DHMV II (Flanders) |
| Valkenberg | [valkenberg.ride.json](routes/valkenberg.ride.json) | 0.9 km | DHMV II (Flanders) |
| Mont Ventoux (Bédoin) | [ventoux_bedoin.ride.json](routes/ventoux_bedoin.ride.json) | 21.5 km | IGN LiDAR HD (France) |
| Mont Ventoux (Malaucène) | [ventoux_malaucene.ride.json](routes/ventoux_malaucene.ride.json) | 21.5 km | IGN LiDAR HD (France) |
| Côte de Wanne | [wanne.ride.json](routes/wanne.ride.json) | 4.6 km | SPW MNT 2021-2022 (Wallonia) |
| Wolvenberg | [wolvenberg.ride.json](routes/wolvenberg.ride.json) | 1.0 km | DHMV II (Flanders) |

## File format

Each `<id>.ride.json` file holds one route as JSON:

| Field | Meaning |
|---|---|
| `format_version` | `1` |
| `id`, `name` | the file's id and the climb's name |
| `source` | `osm` |
| `attribution` | the credit for this file's data |
| `loop` | `false`: each route runs from a start to a finish |
| `total_length_m` | the route's length in metres |
| `scenery_seed` | a seed for made-up roadside scenery |
| `points` | every 5 m: `distance_m` from the start, `altitude_m`, and `curvature_per_m` (1 / bend radius in metres; positive turns right) |
| `road_sections` | stretches that cover the route from start to end without gaps: `start_m`, `end_m`, `surface` (`asphalt`, `cobbles` or `paving_stones`) and `width_m` |
| `segments` | the climb, from its foot to its top: `start_m`, `end_m`, `name`, and its ends on the map, `start_lat`, `start_lon`, `end_lat`, `end_lon` (WGS84 degrees) |
| `land` | the Koppenberg and the Muur van Geraardsbergen only: the ground around the road, described below |

The road is stored as distance, height and bend, not as map coordinates. A line rebuilt from the bends strays from the real road, by up to tens of metres over a climb.

`land` holds two height grids in the route's own frame: x runs along the road's heading at its start and y to its left, in metres from the start, with the road drawn by adding up its bends. `near` is every 4 m, out to about 150 m beyond the road; `far` is every 50 m, out to 6 km. Each grid has `x0_m`, `y0_m` (its first node), `step_m` and `nx`, the nodes in a row along x. Its `heights` are base64 of little-endian unsigned 16-bit values, row after row along y; each value v means `base_m + v × scale_m` metres, and 65535 means no data. The land is Digitaal Hoogtemodel Vlaanderen II, and EU-DEM beyond Flanders.

## How they were made

- **The road**: the OSRM bike route on OpenStreetMap through hand-placed points, with via points where the router would leave the climb. Where the bike route takes a path or a track instead of the road, the car route is used. Distances are measured on the WGS84 ellipsoid.
- **Surface and width**: from the OpenStreetMap way under each piece of the road. `sett`, `cobblestone` and `unhewn_cobblestone` become cobbles, `paving_stones` stays paving stones and the rest is asphalt. A way without a `width` tag keeps its street's width so far, or else gets a guess by road class: 3.5 m for unclassified roads, 5 m for residential streets, 6 m for the others.
- **Height**: from the first terrain model that covers the whole road (Flanders, Wallonia, the Netherlands, France, then EU-DEM), smoothed along it: over 3 m on the 0.5 to 1 m models, 5 m in France and 75 m on EU-DEM. In Flanders and the Netherlands it is the lowest ground within 2 m of the mapped line, since the line can sit on the bank of a sunken lane.
- **Bridges and tunnels**: terrain models give the ground under a bridge or over a tunnel, so the road runs straight from end to end. Bridges are often mapped too short, so each end moves out, up to 30 m, while the ground beyond still changes by more than 0.3 m a metre.
- **Bends**: the road's heading is smoothed over 8 m, and no bend is tighter than a 10 m radius.

## Known limits

- Widths without a `width` tag are guesses, so all the Koppenberg's widths are guesses.
- Hairpins tighter than a 10 m radius are drawn wider.
- On EU-DEM climbs (Italy and Spain), the 25 m cells include treetops and roofs. Average grades are right, but the steepest grades come out several points too high.
- The data comes with no warranty of any kind.

A wrong surface, width or road is best fixed on OpenStreetMap itself: <https://www.openstreetmap.org/fixthemap>.
