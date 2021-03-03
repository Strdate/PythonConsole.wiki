You can activate the clipboard tool by hitting `ALT+A`. The shortcut can be changed in mod options. With clipboard tool you can select game objects, which you can then access in your python scripts. The tool also shows some basic information about the object (id, position, asset...). You can select these objects:

* Buildings
* Props
* Trees
* Segments (roads)
* Nodes (intersections)

As well as that, you can select any point on the map by holding `SHIFT`. If you experience problems when selecting short segments (you always end up selecting the node instead), use right button on your mouse.

When you select an object it is automatically accessible in your script in the `cb` (short for clibboard) variable.

Execute this snippet to get basic information about the object:

`print(cb)`

Execute this snippet to get list of all properties and functions that you can call on the object:

`help(cb)`

You can select multiple object by holding `CTRL`. These objects are then accessible in the `cba[..]` (clipboard array) variable. The `SHIFT` and `CTRL` keys can be combined.