# How to download geospatial data

To run the geodata integration pipeline [geodata-rdf-integration.py](src/python/geodata-rdf-integration.py), you first must download the corresponding original geometries from <https://geodienste.ch>.

To do this:
  1. Go to <https://geodienste.ch>
  2. Select dataset *Nutzungsflächen*
  3. Click *"Daten beziehen"*
  4. Select "GeoPackage" and cantons you want.
  5. Download data, rename it as "data.gpkg" and move it into the folder `/data`.

Then, you may run

``` bash
bash src/geodata.bash
```

> [!NOTE]
> Before the upload to LINDAS, the geodata is compressed. This gzip compression increases upload speed by about 10 times.