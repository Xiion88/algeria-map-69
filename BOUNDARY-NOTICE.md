# Boundary data attribution

Map boundaries: © OpenStreetMap contributors. The boundary data are available under the Open Data Commons Open Database License (ODbL 1.0).

- Attribution and terms: https://www.openstreetmap.org/copyright
- License text: https://opendatacommons.org/licenses/odbl/1-0/
- Upstream distribution: https://github.com/yasserstudio/geoalgeria (intermediate wilaya boundaries dissolved from commune polygons, as identified by the original map README).
- The embedded SVG paths were retained from the original map build. They are not an official boundary publication. The exact upstream revision and projection/simplification steps were not included; confirm them and any applicable database offer or distribution terms before redistribution.

This notice concerns boundary data, not the application code or Readex Pro font.

## Layers retained from the upstream map

The app-code license does not cover any third-party dataset, including the embedded dam or railway data.

- Rail lines: © OpenStreetMap contributors, ODbL 1.0; simplified for display by the original map authors. Station records: GeoAlgeria, citing OpenStreetMap and Wikidata. See https://geoalgeria.com/sources and https://geoalgeria.com/ferroviaire.
- Where identified as Global Dam Watch in the embedded records, dam coordinates originate from the Global Dam Watch database (CC BY): https://www.globaldamwatch.org/database and https://doi.org/10.1038/s41597-024-03752-9. The original map also cites ANBT for capacity figures and OpenStreetMap for some locations. This update preserves the original records and does not claim an open license for ANBT materials. Exact source revisions were not included in the original map.

## Commune boundaries

The commune view contains all 1,541 outlines from GeoAlgeria, revision [5acaf6ba](https://github.com/yasserstudio/geoalgeria/commit/5acaf6ba2a7ce80542e54c29140033f0f6b9f9fe). The source data lives in the repository's commune-boundary GeoJSON. The map uses projected, display-grade SVG geometry retaining the administrative codes and Arabic/French names, grouped by the 69 parent wilayas. © OpenStreetMap contributors, ODbL 1.0. The projected geometry used to render the map is included in the self-contained HTML as `COMMUNES`; its separate database rights are not granted by the MIT app-code license.
