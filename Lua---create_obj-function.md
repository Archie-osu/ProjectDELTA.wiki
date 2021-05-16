# create_obj function

Creates an in-game object on user-specified coordinates.

## Syntax
```lua
<yyvalue> create_obj(
    <string> Name,
    <real> PosX
    <real> PosY
);
```

## Parameters

``Name``

Type: **String**

The name of the object. Examples: ``obj_mysteryman``, ``obj_gasterblaster``.

``PosX``

Type: **Real Number**

The X position (horizontal) of the created object.

``PosY``

Type: **Real Number**

The Y position (vertical) of the created object.

## Return Value

Type: **YYValue**

The instance ID of the created object.

You can use this ID with GameMaker functions like ``instance_destroy``.

## Example
```lua
local id = create_obj("obj_savepoint", 340, 230); -- Create an obj_savepoint at { 340, 230 }, and save the instance ID in the "id" variable
print(id.realval); -- Print the real value of the "id" YYValue. This is the created instance ID.
```