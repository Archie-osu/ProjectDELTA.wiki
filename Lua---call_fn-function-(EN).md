# call_fn function

Calls a GameMaker: Studio function with user-supplied arguments and returns the result of the function.

## Syntax
```lua
<yyvalue> call_fn(
    <string> Name,
    <yyvalue?> optionalArgs
);
```

## Parameters

``Name``

Type: **String**

The name of the GameMaker function, as seen in the YoYoGames documentation. Examples: ``variable_instance_get``, ``window_set_fullscreen``.

``optionalArgs``

Type: **YYValue array**

Arguments which will get supplied to the called function, parsed from left-to-right.

## Return Value

Type: **YYValue**

The result of the GameMaker function. Use the ``kind`` member or view the YoYoGames documentation to view the return value for your specific function.