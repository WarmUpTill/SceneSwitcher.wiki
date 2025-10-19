## What are macros?
Macros allow you to perform a list of actions when a given set of conditions is met:  

![](https://github.com/user-attachments/assets/ffab9198-970c-4a64-892d-d6e81533b874)

The plugin supports various types of conditions and actions:  

<details>
  <summary>Conditions</summary>
  <ul>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Audio-condition">Audio</a></li>
    <li>Clipboard</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Cursor-condition">Cursor</a></li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Date-condition">Date and time</a></li>
    <li>Display</li>
    <li>File</li>
    <li>Filter</li>
    <li>Folder watch</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Hotkey#hotkey-condition">Hotkey</a></li>
    <li>Idle detection</li>
    <li>MIDI</li>
    <li>Macro</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Media-condition">Media</a></li>
    <li>OBS statistics</li>
    <li>OpenVR</li>
    <li>Plugin state</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Process-condition">Process</a></li>
    <li>Profile</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Show-text-source-with-latest-Twitch-follower#how-can-queues-be-created">Queue</a></li>
    <li>Recording</li>
    <li>Replay buffer</li>
    <li>Run</li>
    <li>Scene</li>
    <li>Scene item order</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Scene-item-transform-condition">Scene item transform</a></li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Scene-item-visibility#scene-item-visibility-condition">Scene item visibility</a></li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Slide-Show-condition">Slide Show</a></li>
    <li>Source</li>
    <li>Streaming</li>
    <li>Studio mode</li>
    <li>Timer</li>
    <li>Transition</li>
    <li>Twitch</li>
    <li>USB</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Variables#variable-condition">Variable</a></li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Video-condition">Video</a></li>
    <li>Virtual camera</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Websockets#websocket-condition">Websocket</a></li>
    <li>Window title</li>
  </ul>
</details>

<details>
  <summary>Actions</summary>
  <ul>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Audio-action">Audio</a></li>
    <li>Clipboard</li>
    <li>File</li>
    <li>Filter</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Http-action">Http</a></li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Hotkey#hotkey-action">Hotkey</a></li>
    <li>MIDI</li>
    <li>Macro</li>
    <li>Media</li>
    <li>Open Sound Control</li>
    <li>Plugin state</li>
    <li>Profile</li>
    <li>Projector</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Show-text-source-with-latest-Twitch-follower#how-can-queues-be-created">Queue</a></li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Random-action">Random</a></li>
    <li>Recording</li>
    <li>Replay buffer</li>
    <li>Run</li>
    <li>Scene collection</li>
    <li>Scene item lock</li>
    <li>Scene item order</li>
    <li>Scene item transform</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Scene-item-visibility#scene-item-visibility-action">Scene item visibility</a></li>
    <li>Screenshot</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Sequence-action">Sequence</a></li>
    <li>Source</li>
    <li>Streaming</li>
    <li>Studio mode</li>
    <li>Switch scene</li>
    <li>System tray notification</li>
    <li>Timer</li>
    <li>Transition</li>
    <li>Twitch</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Variables#variable-action">Variable</a></li>
    <li>Virtual camera</li>
    <li>Wait</li>
    <li><a href="https://github.com/WarmUpTill/SceneSwitcher/wiki/Websockets#websocket-action">Websocket</a></li>
    <li>Window</li>
  </ul>
</details>

## Macro tab overview
The "Macro" tab is the second tab of the settings window.

The macro tab is mainly divided into three sections:
1. The list of available macros.  
Each macro can be paused by unticking the checkbox next to its name.
2. The conditions of the currently selected macro.
3. The actions of the currently selected macro.

![ezgif-7-4695e4802d](https://github.com/user-attachments/assets/d7047e23-5b18-46f8-9750-d0b7d4dda907)

With version 1.24.0 another section was introduced.  
The "else action" section, which allows you to define actions to be executed in case the conditions are *not* met.  
You can access it by moving the other sections up.  

![else](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/7f194ace-db5b-4c92-bc3a-1211adca5139)


## Creating a new macro

In the following example we will create a macro to automatically switch to a scene "End Scene" if the output of a video source has not changed for a specified amount of time.

First we switch to the Macro tab if you have not done so already.
Here we add a new macro by clicking the plus symbol on the lower left and enter a name for our new macro.

![CreateMaro1](https://github.com/user-attachments/assets/80189733-7282-48c5-aeca-7afc28e5d06c)

Now we have to add the condition we want to trigger the automated scene switch by clicking the corresponding plus symbol (1) and selecting the type of the condition we want to use.
As we want use video based scene switching we select the type "[Video](Video-condition)".

![CreateMaro2](https://github.com/user-attachments/assets/bd591e35-ec4e-4c62-93a6-f2c8a8b74469)

The next step is to configure the settings of this condition.
We select the video source we want to monitor (Media Source) and the type of monitoring we want to take place ("has not changed").
Finally we add a [duration modifier](https://github.com/WarmUpTill/SceneSwitcher/wiki/Macro-duration-modifiers) by pressing the small clock icon  and configure it to our liking.  

As a last step we have to specify the action that has to be performed if the condition we specified above is true.  
To do this we have to add a new action to our macro by pressing the plus button in the lower middle of the macro tab.

The default action that is chose is already our desired one - "Switch scene" - so we do not have to adjust the type of the action.
However, we have to select the scene we want to switch to and the transition type we want to use.

![CreateMaro3](https://github.com/user-attachments/assets/540829ac-7927-4397-be1e-4f065eec016b)

The macro is now set up and will be active if the [plugin is running](Starting-and-stopping-the-plugin).

Here is a quick demo:  
![CreateMaro4](https://github.com/user-attachments/assets/3fc6777d-da90-4e01-88da-43da2000adb8)

## Additional macro settings

### Run Macro

You can use the "Run Macro" button to test the actions of the currently selected macro.  
If the macro has actions in the "else" section, you can hold down the Shift key to run them instead of the regular actions.

![other-options-run](https://github.com/user-attachments/assets/88a0e8a4-fccf-4125-899f-e3b39c588294)

### Run macro in parallel to other macros

If you check this box, the actions of the currently selected macro will be executed in parallel to the actions of other macros.  
This can be useful if you have long running actions which would otherwise block the execution of other macros until they complete.

![other-options-parallel](https://github.com/user-attachments/assets/6d8b38c5-1dd4-442a-a487-4bae47217f04)

### Perform actions only on condition change

If this option is checked, the actions or else-actions of the currently selected macro will only be executed when the overall condition result changed.  

![other-options-on-change](https://github.com/user-attachments/assets/3dde1381-3f25-47ab-9b2c-c6534b84e1d7)

So for example, if you have set up the following macro the "mute" and "unmute" of the microphone will only take place when the scene was changed to or away from to the "BRB Scene" scene.  
So, you can manually mute or unmute the microphone after the fact.  
With the option unchecked you will not be able to manually mute or unmute the microphone as it will immediately muted or unmuted again.  

![image](https://github.com/user-attachments/assets/15e04797-846e-4b50-9f1c-778abe55a559)

### More macro settings

Additional macro settings can be found under the gear icon in the top right of the macro tab.

![other-options-other](https://github.com/user-attachments/assets/708c4612-712c-4b42-a337-e72d21448e48)

![MacroSettings](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/d4afd675-5e30-4fea-b7e1-8563e3b64025)

For example you can create [docks](Macro-docks) to control you macros without having to open the macro tab.  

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