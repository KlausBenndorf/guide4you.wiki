### `map.api.cancelInteractions()`
cancels current interaction (for example drawing a geometry)

### `map.api.geometry.draw(type, options)`
draw geometry on map.  
type can be `'Point'`, `'LineString'`, `'Polygon'`, `'Circle'` or `'Box'`.  
options is a javascript object can have the following properties:
* `srId`: If set the resulting coordinates will be transformed to this projection. Should be a common identifier (i.e. `'EPSG:4326'`). Defaults to map projection.
* `format`: Can be `'wkt'` or `'array'`. Determines the output format of the geometry.
* `style`: Can be a style or styleId referring to style configured in the client config. Defaults to `'#drawStyle'`
* `cssCursor`: Set a css cursor. See https://developer.mozilla.org/en-US/docs/Web/CSS/cursor for possible values. Defaults to `'crosshair'`
* `cursorRadius`: If set to value > 0, a circle under the mouse pointer is shown. Default to 0.
* `showCircleRadius`: If set to true a line showing the length of the drawn circle is shown. Defaults to false.

Returns promise with the drawn data or `null` if the interaction has been cancelled.

example:  
`map.api.geometry.draw('Point', { srId: 'EPSG:4326' }).then(function (wkt) { console.log(wkt) })`

### `map.api.geometry.show(wkt)`
Shows a geometry on the map. wkt should be a wkt string.  
Returns id that can be used to remove the geometry from the map.

### `map.api.geometry.hide(id)`
Removes geometry with id

### `map.api.printToScale.showFrame(extent)`
show Frame for printing to scale. `extent` should be an array with 4 elements [minx, miny, maxx, maxy].  
Frame is draggable.

### `map.api.printToScale.getFrame()`
Return current extent of frame

### `map.api.printToScale.hideFrame()`
Hide frame (alternatively: map.api.cancelInteractions())

### `map.api.alkisBuch.selectByGeometry(wkt)`
Select a geometry in alkisBuch (not available in public guide4you)

### `map.api.view.getExtent()`
Returns extent of the current view

### `map.api.view.fitExtent(extent)`
Sets view to the given extent

### `map.api.move.toExtent(extent)`
Move (animated) view to the given extent

### `map.api.move.toPoint(point)`
Move (animated) view to the point

### `map.api.transform.coordinate(coordinate, from, to)`
Transform coordinate from one projection to another

### `map.api.transform.extent(extent, from, to)`
Transform extentfrom one projection to another

### `map.api.transform.WKT(wkt, from, to)`
Transform wktfrom one projection to another