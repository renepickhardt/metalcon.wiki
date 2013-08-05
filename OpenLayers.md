### Overview
We want to use [OpenLayers](openlayers.org), a API for querying data from Open Streetmaps to display geodata for our users, for example to show Metalheads in your proximity.
There is already a good [wiki](http://wiki.openstreetmap.org/wiki/OpenLayers) out there  but I try to boil it down to some important informations on how to use it and get started.
As addition to that, there is a [documentation](http://dev.openlayers.org/releases/OpenLayers-2.13.1/doc/apidocs/files/OpenLayers-js.html) of the Javascript file available that is the base of the whole API. 

### Getting started
First of all, some basic use-cases of the API. To create a simple map you can take a look at this example:

```
  1 <!DOCTYPE HTML>
  2 <title>OpenLayers Simplest Example</title>
  3 <div id="demoMap" style="height:250px"></div>
  4 <script src="http://www.openlayers.org/api/OpenLayers.js"></script>
  5 <script>
  6     map = new OpenLayers.Map("demoMap");
  7     map.addLayer(new OpenLayers.Layer.OSM());
  8     map.zoomToMaxExtent();
 9 </script>
```

I will go over the lines in detail. The concept of OpenLayers are as the name might give away the Layers. You can create a new layer when you want to show more informations, for examples put markers on the map. And the Map itself is also a layer.
So to start you create a new map object from the constructor with `map = new OpenLayers.Map("demoMap")` This invokes the constructor and creates a new blank map object, that is put on the position of the div, in this case named "demoMap"
Then the concept of the layers comes to show. We add a layer to the blank map object, in this case the map itself. `map.addLayer(new OpenLayers.Layer.OSM());` If you leave the brakes empty it uses the default map set supplied by OpenStreetMaps, but you can also use your own map, details [here](http://dev.openlayers.org/releases/OpenLayers-2.13.1/doc/apidocs/files/OpenLayers/Layer/OSM-js.html#OpenLayers.Layer.OSM).
The last line of this example just shows one of the ways to manipulate the displayed default parameters for the map, in this case it starts at the maximum zooming level.


### Fun with POIs
In the next example, we try to work with an external source to bind a list of POIs into our map.
```
<html><body>
  <div id="mapdiv"></div>
  <script src="http://www.openlayers.org/api/OpenLayers.js"></script>
  <script>
    map = new OpenLayers.Map("mapdiv");
    map.addLayer(new OpenLayers.Layer.OSM());
 
    var pois = new OpenLayers.Layer.Text( "My Points",
                    { location:"./textfile.txt",
                      projection: map.displayProjection
                    });
    map.addLayer(pois);
 
    //Set start centrepoint and zoom    
    var lonLat = new OpenLayers.LonLat( 9.5788, 48.9773 )
          .transform(
            new OpenLayers.Projection("EPSG:4326"), // transform from WGS 1984
            map.getProjectionObject() // to Spherical Mercator Projection
          );
    var zoom=11;
    map.setCenter (lonLat, zoom);  
 
  </script>
</body></html>
```
A bit of the code stays the same as before, we create a empty map and add the default OSM map. Next we create a new layer, called "MyPoints" and give him as a parameter the location of a text file, filled with a list of POIs.
After you're done with that you just add the new layer on top of the old one with `map.addLayer(pois);`
As a last step you define the default coordinates the map shows when the site loads. The first part of that `new OpenLayers.LonLat( 9.5788, 48.9773 )` sets the coordinates, the second part ` .transform(new OpenLayers.Projection("EPSG:4326"),map.getProjectionObject()); ` transforms the coordinates to the spherical mercator projection norm. As final step you use the just defined parameter to set the map. `map.setCenter(lonLat,zoom);`
We need to find out if its possible to easily use other input format for the input data, for example csv.
Just for completion, the textfile that is used as input for the POIs looks like this:
```
lat	lon	title	description	icon	iconSize	iconOffset
48.9459301	9.6075669	Title One	Description one<br>Second line.<br><br>(click again to close)	Ol_icon_blue_example.png	24,24	0,-24
48.9899851	9.5382032	Title Two	Description two.	Ol_icon_red_example.png	16,16	-8,-8
```