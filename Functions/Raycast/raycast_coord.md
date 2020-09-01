### Description

Checks if there's a collision between two points and returns coordinates.



### Syntax

`raycast_coord(x1, y1, x2, y2, obj, qua)`

| Parameter | Description                                            |
| --------- | ------------------------------------------------------ |
| x1        | Point A's X.                                           |
| y1        | Point A's Y.                                           |
| x2        | Point B's X.                                           |
| y2        | Point B's Y.                                           |
| obj       | The object you're looking a collision for.             |
| qua       | The quality of the check (0-1). The higher the slower. |

**Returns:** Array



Array values:

| Index | Coord. |
| ----- | ------ |
| 0     | x      |
| 1     | y      |



### Example

```GML
var pos = raycast_check(room_width/2, 0, room_width/2, room_height, obj_player, 1);
show_message("Found you at "+string(pos[0])+", "+string(pos[1])+"!");
```

The code above will display a message containing the coordinates where the obj_player is colliding with a line.



### Map

[PoshoLib](https://github.com/PoshoDev/PoshoLib/wiki) / [Posho_Raycast](https://github.com/PoshoDev/PoshoLib/wiki/Posho_Raycast) / raycast_coord