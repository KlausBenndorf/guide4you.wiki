### `map.api.cancelInteractions()`
cancels current interaction (for example drawing a geometry)

### `map.api.geometry.draw(type, options)`  
draw geometry on map.  
type can be `'Point'`, `'LineString'`, `'Polygon'`, `'Circle'` or `'Box'`.  
options is a javascript object can have the following properties:
* `srId`: If set the resulting coordinates will be transformed to this projection. Should be a common identifier (i.e. `'EPSG:4326'`. Defaults to map projection.
* `format`: Can be `'wkt'` or `'array'`. Determines the output format of the geometry.
* `style`: Can be a style or styleId referring to style configured in the client config. Defaults to '#drawStyle'
* `cssCursor`: Set a css cursor. See https://developer.mozilla.org/en-US/docs/Web/CSS/cursor for possible values. Defaults to `'crosshair'`
* `cursorRadius`: If set to value > 0, a circle under the mouse pointer is shown. Default to 0.
* `showCircleRadius`: If set to true a line showing the length of the drawn circle is shown. Defaults to false.
returns promise with the drawn data or `null` if the interaction has been cancelled.

example:  
`map.api.geometry.draw('Point', { srId: 'EPSG:4326' }).then(function (wkt) { console.log(wkt) })`

// gibt id zurück, die zum wieder löschen verwendet werden kann
map.api.geometry.show(wkt)

// löscht geometry mit id
map.api.geometry.hide(wkt)

// zeige Druckrahmen. Bekommt Extent in Kartenkoordinaten. Extent sollte
Array mit 4 Elementen sein [minx, miny, maxx, maxy]
map.api.printToScale.showFrame(extent)

// Gib Extent des aktuellen Druckrahmens zurück
map.api.printToScale.getFrame()

// verstecke druckrahmen wieder (alternativ: map.api.cancelInteractions())
map.api.printToScale.hideFrame()

// gebe eine Geometrie an ALKISBuch
map.api.alkisBuch.selectGeometry(wkt)

// sonst gibt es (bisher) noch:
map.api.view.getExtent()
map.api.view.fitExtent(extent)

map.api.move.toExtent(extent)
map.api.move.toPoint(point)

map.api.transform.coordinate(coordinate, from, to)
map.api.transform.extent(extent, from, to)
map.api.transform.WKT(wkt, from, to) 