## What are macros?
Macros allow you to perform an arbitrary amount of actions if a set of conditions is met.  
Macros will only be checked and executed if the plugin is running.  
See [here](Starting-and-stopping-the-plugin) how to start and stop the plugin.

Currently supported condition types are:
* [Audio](Audio-condition)
* [Cursor position](Cursor-condition)
* [Date and time](Date-condition)
* File
* Filter
* [Hotkey](Hotkey#hotkey-condition)
* Idle detection
* MIDI
* Macro
* [Media](Media-condition)
* OBS statistics
* OpenVR
* Plugin state
* [Process](Process-condition)
* Profile
* Recording
* Replay buffer
* Run
* Scene
* Scene item order
* [Scene item transform](Scene-item-transform-condition)
* [Scene item visibility](Scene-item-visibility#scene-item-visibility-condition)
* [Slide Show](Slide-Show-condition)
* Source
* Streaming
* Studio mode
* Timer
* Transition
* Twitch
* [Variable](Variables#variable-condition)
* [Video](Video-condition)
* Virtual camera
* [Websocket](Websockets#websocket-condition)
* Window title

Currently supported action types are:

* [Audio](Audio-action)
* File
* Filter
* [Http](Http-action)
* [Hotkey](Hotkey#hotkey-action)
* MIDI
* Macro
* Media
* Open Sound Control
* Plugin state
* Profile
* Projector
* [Random](Random-action)
* Recording
* Replay buffer
* Run
* Scene collection
* Scene item lock
* Scene item order
* Scene item transform
* [Scene item visibility](Scene-item-visibility#scene-item-visibility-action)
* Screenshot
* [Sequence](Sequence-action)
* Source
* Streaming
* Studio mode
* Switch scene
* System tray notification
* Timer
* Transition
* Twitch
* [Variable](Variables#variable-action)
* Virtual camera
* Wait
* [Websocket](Websockets#websocket-action)


## Macro tab overview
By default the "Macro" tab is the second tab of the settings window.

The macro tab is mainly divided into three sections:
1. The list of available macros.  
Each macro can be paused by unticking the checkbox next to its name.
2. The conditions of the currently selected macro.
3. The actions of the currently selected macro.

![](https://i.imgur.com/8IAfibs.png)

With version 1.24.0 another section was introduced.  
The "else action" section, which allows you to define actions to be executed in case the conditions are *not* met.  
You can access it by moving the other sections up.  

![else](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/7f194ace-db5b-4c92-bc3a-1211adca5139)


## Creating a new macro

In the following example we will create a macro to automatically switch to a scene "test1" if the output of a video source has not changed for a specified amount of time.

First we switch to the Macro tab if you have not done so already. (1)
Here we add a new macro by clicking the plus symbol on the lower left (2) and enter a name for our new macro.

![](https://obsproject.com/forum/attachments/macrotab-png.75836/)


Now we have to add the condition we want to trigger the automated scene switch by clicking the corresponding plus symbol (1) and selecting the type of the condition we want to use (2).
As we want use video based scene switching we select the type "[Video](Video-condition)".

![](https://obsproject.com/forum/attachments/videocondition-png.75837/)


The next step is to configure the settings of this condition.
We select the video source we want to monitor (1) and the type of monitoring we want to take place (2).
For this particular use case we choose "hos not changed".
Finally we add the time constraint by pressing the small clock icon (3) and configure it to our liking.  
For more information regarding time constraints see [here](Macro-time-restrictions).

![](https://obsproject.com/forum/attachments/videoconditionsettings-png.75838/)

As a last step we have to specify the action that has to be performed if the condition we specified above is true.  
To do this we have to add a new action to our macro by pressing the plus button in the lower middle of the macro tab.
![](https://obsproject.com/forum/attachments/addaction-png.75840/)


The default action that is chose is already our desired one - "Switch scene" - so we do not have to adjust the type of the action.
However we have to select the scene we want to switch to (1) the transition type we want to use (2) and the duration of the transition (3).
(The duration can be left at "0" to use whatever is configured as the current transition duration)

![](https://obsproject.com/forum/attachments/switchscenesettings-png.75841/)

The macro is now set up and will be active if the [plugin is running](Starting-and-stopping-the-plugin).

## Additional macro settings

Additional macro settings can be found under the gear icon in the top right of the macro tab.

![MacroSettings](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/d4afd675-5e30-4fea-b7e1-8563e3b64025)


## In which order are macros executed?

The macros are executed from the top to the bottom of the macro list.  
So assuming you have the following macros set up and all their conditions are met ...

![image](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/cabc4e33-802e-4063-a802-79d88ced24a5)

... first the actions of `Macro 1` would be executed, followed by `Macro 2`, and finally `Macro 3`.

## In which order are macro conditions evaluated?</summary>

The conditions are checked from the top to the bottom.  
So assuming you have the following conditions set up in a given macro ...

![1710329364264](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/d6dc77bd-dfdc-4fc7-8670-5d358ffa5325)  

... they would be evaluated as `(((Scene) or File) and Audio)`.