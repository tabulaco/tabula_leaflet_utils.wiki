# Leaflet utils #
Its a set of helper functions to create geographic visualizations in [leafletJS](http://www.leafletjs.com)

# How to use #
* Install dependecy with npm
```
> npm install --save-dev tabula_leaflet_utils 
```
* Create an object of `MapRenderer`
```javascript
var leaflet_utils = require("tabula_leaflet_utils");
var map_helper = new leaflet_utils.MapRenderer();
```
## Helper functions ##
### Render Polygon ###
```javascript
renderPolygon(
  {
    map : myMap, //Instance of L.map
    json : myJson //JS Object
  }
)
```