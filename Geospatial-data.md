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

# Querying geospatial data

If you have chosen to include geospatial data during the running of the graph-processing.sh pipeline, you can [query the graph for multipolygons](https://s.zazuko.com/36J1nA6) of crop areas and depict them in a map using a query like this:

```sparql
PREFIX schema: <http://schema.org/>
PREFIX geosparql: <http://www.opengis.net/ont/geosparql#>
PREFIX : <https://agriculture.ld.admin.ch/crops/>
PREFIX canton: <https://ld.admin.ch/canton/>
SELECT *
FROM <https://lindas.admin.ch/foag/crops>
WHERE {
  ?cultivation :cultivationtype / :partOf* / schema:name "Leguminosen"@de ;
    geosparql:asWKT ?geometry ;
    :canton canton:1 .
}
```

![](https://github.com/user-attachments/assets/cc1cf3a1-b639-4915-9f59-167aad3c839f)

More queries can be found in the `~/queries/` folder.
