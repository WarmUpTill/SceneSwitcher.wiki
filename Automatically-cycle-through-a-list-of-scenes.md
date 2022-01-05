To automatically cycle through a list of scenes you can set up a macro similar to this one:

![](https://i.imgur.com/gqcctOs.png)

1. The condition "Advanced scene switcher is running" is used as it is always true as long as the plugin is running and thus will make sure our automated scene switches always take place.
2. The first action to be added to our macro is the first scene in the sequence we want to switch to.
In the above example this is the scene "test1".
If you want to wait before continuing with the next actions until the scene transition is complete make sure to check "Wait until transition to target scene is complete".
3. Next we add a delay before switching to the next scene in the sequence by inserting a "Wait" action.
In this example a duration of 5 seconds is used.
4. Now another action to switch scenes - this time to scene "test2" - can be added.
Repeat steps 3 and 4 for each scene and delay you wish to add to your sequence.
5. Make sure to end your action list with a "Wait" action as otherwise the sequence will immediately start switching back to the first scene in your sequence once the last scene is reached.
6. If you have other macros which you do not want to block with your continuously running scene sequence make sure to check "Run macro in parallel to other macros".
7. If you should want to stop your automated scene switch from running you can pause the macro by unchecking the box next to the macros name.
(This can also be done via hotkey - check the OBS settings window to configure a corresponding key binding)

Note: It is also possible to set this up using the "Sequence" tab, but in general it is recommended to use the "Macro" tab as it is much more powerful and customizable.