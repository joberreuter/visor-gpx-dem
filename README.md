# Visor GPX + DEM Chile

Aplicación web para visualizar varios tracks GPX a la vez y calcular su **desnivel positivo (D+) y negativo (D−)** a partir de un modelo digital de elevación (DEM), además de la elevación registrada por el GPS.

**Úsala en línea:** https://joberreuter.github.io/visor-gpx-dem/

## Qué hace

- Muestra varios GPX sobre un mapa (OpenTopoMap, OpenStreetMap o imagen satelital de Esri, con sombreado opcional).
- Obtiene la elevación del DEM **Terrarium** (Mapzen/AWS, en línea) o de un **GeoTIFF local** (Copernicus GLO-30, ALOS 12,5 m, NASADEM, REMA…). Acepta EPSG:4326, UTM WGS84, SIRGAS 2000 UTM, SIRGAS-Chile, 3857 y 3031.
- Calcula D+ y D− con un umbral de histéresis y un paso de remuestreo configurables.
- Compara la elevación GPS con la del DEM (sesgo y RMSE).
- Muestra perfiles de elevación interactivos.
- Compara cada track con una ruta planificada: % de la ruta realizada, % fuera de ruta y tramos marcados en el mapa.
- Exporta los resultados a CSV y cada track a GPX con elevaciones del DEM.

## Privacidad

Todo se procesa en tu navegador. Los archivos GPX y GeoTIFF **no se suben a ningún servidor**. Solo se descargan teselas de mapa y de elevación.

## Uso sin conexión al sitio

Es un único archivo `index.html`: puedes descargarlo y abrirlo con doble clic. Necesita conexión a internet para cargar las librerías, el mapa y el DEM Terrarium.

## Créditos y datos

- Mapas: © [OpenStreetMap](https://www.openstreetmap.org/copyright), [OpenTopoMap](https://opentopomap.org) (CC-BY-SA), Esri.
- Elevación: [Mapzen Terrain Tiles en AWS Open Data](https://registry.opendata.aws/terrain-tiles/) (SRTM, GMTED, ETOPO1 y otras fuentes).
- Librerías: [Leaflet](https://leafletjs.com), [Chart.js](https://www.chartjs.org), [geotiff.js](https://geotiffjs.github.io), [proj4js](http://proj4js.org).

## Licencia

[MIT](LICENSE)
