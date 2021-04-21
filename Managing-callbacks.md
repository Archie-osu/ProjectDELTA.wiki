# Creating Callbacks
So, you're trying to do something on a certain game event?
Well, Project DELTA, starting with version 3.0.0 provides a way to do just that.

Enter callbacks: An all-powerful tool to help you do anything you desire on a certain game event.

Let's start with the basics - creating and registering a callback.

***

**IMPORTANT: All callback functions must have the same prototype.**

`void ExampleCallback(RValue** ppResult, int* pArgCount, RValue** ppArgs);`

If you're using the `FRAME_BEGIN` or `FRAME_END` callback type, all these arguments will (and must) be zero.

You should also refrain from accessing the pointers, as that may generate unhandled memory access violations.

Assuming all callbacks will be called on the current frame, the callbacks will be called in this order:

1. `SCRIPT_EXEC_BEGIN`
2. `DRAW_BEGIN`
3. `DRAW_END`
4. `SCRIPT_EXEC_END`
5. `FRAME_BEGIN`
6. `FRAME_END`

You may use the `gDelta.CallbackManager` object to register and unregister your callbacks.

This global object is available to anything including the `PD.hpp` file.