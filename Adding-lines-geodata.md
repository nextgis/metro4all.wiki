Go to [Overpass turbo](http://overpass-turbo.eu).

Zoom to city extent that encompasses the whole subway system.

Run Overpass query by copying and pasting query below and presssing Start:

```XML
<!--
This query looks for nodes, ways and relations 
with the given key/value combination.
Choose your region and hit the Run button above!
-->
<osm-script>
  <query type="relation">
    <has-kv k="route" v="subway"/>
    <has-kv modv="not" k="proposed" v="yes"/>
    <bbox-query {{bbox}}/>
  </query>
  <union>
    <item/>
    <recurse type="down"/>
  </union>
  <print mode="body"/>
</osm-script>
```

Save result as GeoJSON.

Open GeoJSON in QGIS. When it asks what to add, choose lines (not point).

Save new layer as ESRI Shapefile.

Start editing geometries to:

* remove extra lines
* convert to single line if the routes are shared (keep double lines if they are not)


Edit table of attributes to:

* remove all fields except two
* populate field NAME with line name
* populate color field with hex for color

Save.

Save just edited layer as lines.geojson in a particular folder.