# Using tiled editor
To create a basic dungeon layout you can use Tiled, a freely available open-source [editor for tiled maps](http://www.mapeditor.org/). A map for a single level should consist of several layers:

* floor
* walls ( split into separate layers: north walls, south walls, east walls, west walls)
* columns (optional)
* ceiling

To draw in each layer of the map images from **only one tileset** should be used. However, the same tileset can be used in several layers. For example we have a tileset "wallTiles" which is used to paint on the layers "wallTilesN" (for north walls) and "wallTilesS" (for south walls).

When saving the map file (*.tmx format) make sure you save the data as XML. For this go to Edit->Preferences and from the drop-down menu "Store tile layer data as:" choose XML.

Here is the illustration of the tiled editor and basic dungeon layout:
![](https://github.com/ydGit/DungeonMore/blob/master/Previews/usingTiled01.png)

# Referring to actual models
Each element of the tileset (tile) must correspond to a specific 3D model which will be used when building a 3D model of the dungeon. To specify the name of the model, right click on the particular tile from you tileset and select "Tile properties". Create a property "prefabName" (NOTE the lowercase of the first letter) and assign it a value -- the name of the 3D object. For example
![](https://github.com/ydGit/DungeonMore/blob/master/Previews/usingTiled02.png)
here we refer to the 3D model of the simple wall tile "wallTile01".

To illustrate further, consider a dungeon set "Brunstom" which has the following models:

* ceiling/models/ceiling01 --> "prefabName = ceiling01"
* column/models/column01 --> "prefabName = column01"
* door/models/door01 --> "prefabName = door01"
* floor/models/floorTile01 --> "prefabName = floorTile01"
* wall/models/wall01 --> "prefabName = wall01"

NOTE: it is assumed that the file name where the model is stored and the name of the object are the same. Here is an example of the object named "wallTile01", which must be stored in the file "wallTile01" and the prefabName used in the tileset must be "wallTile01":

![](https://github.com/ydGit/DungeonMore/blob/master/Previews/usingTiled03Blender.png)

# Putting it all together

When you have all the models and textures put in proper folders, say "long_path/myDungeon", make sure you have a folder named "levels" there. In that folder two important files must be present:

* currentLevel -- an XML file saved by Tiled, after you created your layout.
* levelGenerator -- Blend file with the script, which reads the "currentLevel" file and assembles the dungeon from models lying in their respective folders. When opened, this file shows two windows: the first one with the script, the second with the dungeon (if ready):

![](https://github.com/ydGit/DungeonMore/blob/master/Previews/usingTiled04Generator.png)

If everything works properly, pressing "Run script" assembles the dungeon.