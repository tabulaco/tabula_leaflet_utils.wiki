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
The MapRenderer object can also save different styles for rendering
```javascript
var map_helper = new leaflet_utils.MapRenderer(
  {
    circleOptions : ..., //Options for the circles to be rendered
    hover_style : ..., //Style when a feature is hovered
    selected_style : ...,//Style when a feature is selected
    unselected_style : ...//Style when a feature is unselected
  }
);
```
## Helper functions ##
### Render Polygon ###
To render polygons, use the helper function giving the map instance and the geojson
```javascript
map_helper.renderPolygon(
  {
    map : myMap, //Instance of L.map
    json : myJson //JS Object
  }
);
```
To create basic interaction for hovering, use callbacks for mouseover and mouseout
```javascript
map_helper.renderPolygon(
  {
    map : myMap, //Instance of L.map
    json : myJson, //JS Object
    mouseover : function(e)
    {
      e.target.setStyle(map_helper.hover_style);
    },
    mouseout : function(e)
    {
      e.target.setStyle(map_helper.unselected_style);
    }
  }
)
```