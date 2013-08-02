### Overview
We want to use [OpenLayers](openlayers.org), a API for querying data from Open Streetmaps to display geodata for our users, for example to show Metalheads in your proximity.
There is already a good [wiki](http://wiki.openstreetmap.org/wiki/OpenLayers) out there  but I try to boil it down to some important informations on how to use it and get started.
As addition to that, there is a [documentation](http://dev.openlayers.org/releases/OpenLayers-2.13.1/doc/apidocs/files/OpenLayers-js.html) of the Javascript file available that is the base of the whole API. 

### Getting started
First of all, some basic use-cases of the API. To create a simple map you can take a look at this example:

```  <!DOCTYPE HTML>
   <title>OpenLayers Simplest Example</title>
   <div id="demoMap" style="height:250px"></div>
   <script src="OpenLayers.js"></script>
   <script>
       map = new OpenLayers.Map("demoMap");
       map.addLayer(new OpenLayers.Layer.OSM());
       map.zoomToMaxExtent();
  </script>
```