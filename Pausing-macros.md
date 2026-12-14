Paused macro's conditions will not be checked and thus their actions will not be executed.  
This will allow you disable resource intensive operations (e.g. the video condition) when they are not needed or set up more intricate macro rules.

Unpaused macros are marked with a ticked checkbox next to the macros name.  
If the checkbox is not ticked the macro is currently paused.  

![PauseIndividualExample](https://user-images.githubusercontent.com/19472752/158069935-2d075c70-fcff-47f2-87dd-b1d31e310790.PNG)

To change the "paused" state of a macro you can ...

### Manually pause macros on the macro tab
To pause a macro untick the checkbox in front of the macros name.  
To unpause it tick the checkbox.  
You can also select multiple macros and use the "Pause" or "Unpause" entries of the context menu.  
Unticking the checkbox of a [macro group](Macros#macro-list) pauses all macros in that group.  

### Use hotkeys pause macros
By default each macro registers hotkeys to pause, unpause, or toggle the paused state of the macro.  
The keys can be bound in OBS' settings menu.  
The hotkeys can be turned off for individual macros and for new macros in the macro settings (see below).  
![PauseHotkey](https://user-images.githubusercontent.com/19472752/158070086-aa061b46-8c87-4fd2-b050-f03a09b0aa86.PNG)

### Use the action "Macro" to pause macros
The macro action "Macro" can be used to pause or unpause other macros or even the currently running macro.  
![PauseAction](https://user-images.githubusercontent.com/19472752/158070240-40d47ed7-d0e1-49a7-8dfe-833fd4eaabce.PNG)  

### Pause state on startup
In the macro settings you can choose whether a macro starts paused, unpaused, or in the state it was last in when OBS is started.

### How to enable registering of pause hotkeys for a given macro / new macros

The video below shows how to access the macro settings to enable the registering of hotkeys and how to use them:  
![PauseHotkey](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/c7df05dd-de7d-4c32-a4bf-1ff9370bf576)
