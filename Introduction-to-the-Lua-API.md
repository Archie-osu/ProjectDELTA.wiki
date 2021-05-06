# The Lua API - your best friend in PD v3
If you're upgrading from v2, you've certainly heard of Lua scripts.

These are scripts that you paste into the PD console, which can then modify stuff in your game.
***
So, you want to create your own scripts?

It's simple. First, test the functionality of the console by ``dbg-echo <some text>``, the console should then display ``<some text>``.

If you know if the Lua VM works, you can try calling a game function. The simplest ones to call are the ones without arguments.

If you have a function that takes no arguments, you can call it from the Lua script by doing ``call_fn("function_name")``, where ``function_name`` can be anything, like ``room_goto_next``.
***
## Constructing arguments
When it comes to calling advanced functions, you might have to supply some arguments. The most common functions want numbers as arguments (commonly called Real in GameMaker).

This is an example on how to change rooms:

```lua
local room_index = yyvalue.new(123); -- Automagically set up the YYValue with the value 123 (Real type assumed)
call_fn("room_goto", room_index); -- Call the game function
```

Alternatively, you can use YYValues and set the type directly.
```lua
local room_index = yyvalue.new(); -- Create a new, unset YYValue
room_index.kind = yykind.real; -- Set the appropriate kind
room_index.realval = 122; -- Set the appropriate value (only set the one which goes with the kind!)

call_fn("room_goto", room_index); -- Call the game function
```