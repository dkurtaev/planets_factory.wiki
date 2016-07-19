Planets Factory tool used for modeling planetoids.

### Working space
After run, you will see main editor view. It's for showing and editing model state.  
Navigation:
```
+---------+------------------------------+
|         |                    | metrics |
| actions |                    +---------+
|         |                              |
|         |                              |
+---------+         editor space         |
|                                        |
|                                        |
+----------------------------------------+
| console                                |
+----------------------------------------+
```
![](https://cloud.githubusercontent.com/assets/15741729/16944385/f99249a6-4da8-11e6-9ae2-5db7f3cbb066.png)

Available actions in left top of view:

| Title       | Action                                    | Shortcut          |
|-------------|-------------------------------------------|-------------------|
|        Color| Enable/Disable drawing on planet's texture| ```Ctrl```+```c```|
|      Palette| Select color from palette                 |                   |
|   Brush size| Change drawing brush size                 |                   |
|   Terrain up| Growing up vertices area                  |                   |
| Terrain down| Growing down vertices area                |                   |
|         Grid| Show/Hide triangles grid                  | ```Ctrl```+```g```|
|         Mesh| Show/Hide mesh                            |                   |
|         Save| Save model using internal editor's format | ```Ctrl```+```s```|
|         Load| Save model from file on disk              |                   |

| Mesh & Grid| Grid|
|---|---|
|![](https://cloud.githubusercontent.com/assets/15741729/16944384/f975397e-4da8-11e6-82bb-807820acffb2.png)|![](https://cloud.githubusercontent.com/assets/15741729/16944382/f958bf24-4da8-11e6-83af-625fc1f4ef6e.png)

For moving camera, move your mouse with pressed right button.

|   |   |
|---|---|
|![](https://cloud.githubusercontent.com/assets/15741729/16809054/8a34e242-4927-11e6-8462-733d5a2eed7e.png)|![](https://cloud.githubusercontent.com/assets/15741729/16809079/9e566458-4927-11e6-86ce-8e8f76adfaac.png)|

Move mouse with pressed right button and ```Ctrl``` key for rotating camera around normal of planet surface.  
Move mouse with pressed left button for drawing (check that "Color" action is enabled).

|   |   |
|---|---|
|![](https://cloud.githubusercontent.com/assets/15741729/16809297/732b571a-4928-11e6-8a4e-04fafe7b68dd.png)|![](https://cloud.githubusercontent.com/assets/15741729/16809564/7397e47e-4929-11e6-838e-af28c1a138aa.png)
|

Enable "Terrain up" or "Terrain down" button for terrain manipulations. Press left mouse button for action.  
![](https://cloud.githubusercontent.com/assets/15741729/16944892/430812f8-4dab-11e6-81ca-b64e57520b48.png)

For saving or loading models, enter corresponding commands into console (just starts writing):  
```
save ./model.my
load ./model.my
```