# Using tiled editor
To create a basic dungeon layout one can use Tiled, a freely available open-source [editor for tiled maps](http://www.mapeditor.org/). A map for a single level should consist of several layers:

* floor
* walls ( split into separate layers: north walls, south walls, east walls, west walls)
* columns (optional)
* ceiling

To draw in each layer of the map images from **only one tileset** should be used. However, the same tileset can be used in several layers. For example we have a tileset "wallTiles" which is used to paint on the layers "wallTilesN" (for north walls) and "wallTilesN" (for south walls).