# The Lua API - your best friend in PD v3
If you're upgrading from v2, you've certainly heard of Lua scripts.

These are scripts that you paste into the PD console, which can then modify stuff in your game.
***
So, you want to create your own scripts?

It's simple. First, test the functionality of the console by ``dbg-echo <some text>``, the console should then display ``<some text>``.

If you know if the Lua VM works, you can try calling a game function. The simplest ones to call are the ones without arguments.

If you have a function that takes no arguments, you can call it from the Lua script by doing ``call_fn("function_name")``, where ``function_name`` can be anything, like ``room_goto_next``.
***
## Constructing RValues
When it comes to calling advanced functions, you might have to supply some arguments. This is a little limited currently, but no worries! The most common type, that being the ``Real``, is supported. You can see how an example RValue in constructed here:
```lua
local my_rvalue = RValue.new();
my_rvalue.Kind = 0;
my_rvalue.RealValue = 1234;

set_global("gold", my_rvalue);
```

This also shows another function, ``set_global``, which allows you to set any global variable to a value of your choosing! There's really not much else to say, but be wary of arrays, as they are currently unsupported.