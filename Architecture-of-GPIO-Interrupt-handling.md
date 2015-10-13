From JavaScript we can execute a `setWatch` function which takes as input a callback function and the identity of a GPIO pin.  When the signal level on the pin changes, the callback function is invoked.  Here we supply a primer on how that works.

Within the Espruino code base, there is an implementation of a global static C function that implements `setWatch`.  That function is called `jswrap_interface_setWatch`.  When invoked, it calls `jshPinWatch()`.  That function is a board specific implementation.  Its purpose is to request that the board hardware register an interrupt handler to be called when the signal level on the pin changes.  The implementation of that board specific function is, obviously, up to the board ... however, the logic should be that when an interrupt on the pin is detected, that a call be made to `jshPushIOWatchEvent()` telling it that a pin that is being watched has changed state.

The implementation of `jshPushIOWatchEvent` creates an IO Event and adds it to the IO Event queue by calling `jshPushIOEvent`.  Having added the event to the queue, the interrupt handler will have completed its work.

Within the `jshIdle` processing loop, an examination is made of IO events in the IO event queue.  If there are events waiting to be processed, they are handled there.  When a watch event is detected, the function that was originally defined by the `setWatch` call is invoked.

There are a myriad of additional details in play but at a high level, this is the core set of concepts.