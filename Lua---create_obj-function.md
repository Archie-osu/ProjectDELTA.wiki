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