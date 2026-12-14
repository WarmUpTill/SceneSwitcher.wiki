## Section list

The General tab has the following sections:  
* [Status](General-tab-overview#Status)
* [Save / load settings](General-tab-overview#save--load-settings)
* [General behavior](General-tab-overview#General-behavior)
* [UI settings](General-tab-overview#UI-settings)
* [Transitions](General-tab-overview#Transitions)
* [Match behavior](General-tab-overview#Match-behavior)
* [Priority](General-tab-overview#Priority)
* [Setup wizard](General-tab-overview#setup-wizard)

Each of those will be described in more detail below.  
Screenshots are attached showing their default values.  

## Status

![GeneralTabStatus](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/ff136e4b-cc35-47ba-b439-7a573e2eefd2)

This section allows you to control how often the scene switcher performs its condition checks at (1).  
This will enable you to tweak how responsive the plugin is to changes and how many system resources it is using.  
A lower duration will result in more frequent checks and the plugin being more responsive, but also higher system resource usage.  

The current status of the plugin is displayed at (2) and can be [controlled](Starting-and-stopping-the-plugin) at (3).  
Alternatively you can also open up the "Advanced Scene Switcher" dock widget to do the same.  

(4) will let you control under which circumstances the plugin is started automatically.  

You will also find the important hint here (5) that any [hotkeys](Hotkey#hotkey-condition) you define must be assigned keybinds via the OBS settings menu.  

## General behavior

* **Log level**: Controls how much the plugin writes to the OBS log. See [Troubleshooting](Troubleshooting#logging) for the available levels.  
More detailed levels can massively increase the size of the log files produced by OBS.
* **Show system tray notifications**: Displays a message when the plugin was started or stopped.
* **Display warning if plugins cannot be loaded**: On some setups not all dependencies for all features are available. If this is checked, a warning is displayed when opening the settings window.
* **Do not ask to keep the plugin stopped after an unclean shutdown**: If OBS did not shut down cleanly, for example due to a crash or freeze, the plugin asks whether it should stay stopped on the next start. Check this to skip that question.
* **Lock settings dialog with password**: When enabled, you will be asked to set a password, which must then be entered each time the settings window is opened.  
This is meant to prevent accidental changes. It is not a security feature, as the password is stored as plain text in the scene collection.
* **Disable undo/redo for macro changes**: Stops macro changes from being added to the OBS undo / redo history. See [Undo and redo](Macros#undo-and-redo).

## UI settings

* **Save window position and size**: Always open the settings window in the same location instead of wherever the OBS window is located.
* **Always show macro search**: Usually the macro search bar is only displayed if at least 10 macros exist. If this option is enabled it is always displayed.
* **Always show all feature tabs**: Some tabs, like the Action Queues, Variables, Twitch or Websockets tabs, are hidden until they are first used in a macro. Check this to always show them.
* **Disable filtering by typing in drop down menus**: Some drop down menus allow you to filter the available options by typing into the selection field. As some people prefer to only work with their mouse and this feature reduces the clickable area, it can be disabled here.
* **Disable UI hints**: Disables buttons being highlighted by a green flashing animation.
* **Disable blinking of the inactive status**: Stops the "inactive" status label in the settings window and status dock from blinking.
* **Hide tabs which can be represented via macros**: Unticking this checkbox will show the outdated tabs.  
It is highly discouraged to work with those tabs as development for them has stopped and they will be removed at some point in the future.  
All of their functionality can be represented via macros.

## Save / load settings

This section will allow you to export settings to a file and import settings from a file.  
Note that if you import settings from a file you current settings will be **replaced** with the imported settings.  

![GeneralTabSaveLoad](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/248e4ed5-1d30-4c8f-b3a2-2fcdd7ebcf2a)

## Match behavior

This section is mostly left in for backwards compatibility reasons with the old non-macro tabs.  
If you are using macros it is highly recommended to leave these settings at their default values and instead represent their function as macros themselves.  

(1) allows you to configure at duration during which no actions will be performed if actions were just performed.  
The option at (2) allows you to configure scene switching behaviour to take place if no actions were performed for a given period of time.  

![GeneralTabMatch](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/461ca9ab-ea8a-4c89-a91b-fb5a3fa8b864)

## Transitions

In this section you can modify the behavior of the plugin when it is performing scene switches.  
You can choose to adjust either only the transition overrides, or only the active transition type, or both at the same time.  

![GeneralTabTransition](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/6b49446f-32e5-415f-9396-b2fb32151d8a)

## Priority

Here the priority of different switching methods and the thread priority of the main plugin loop can adjusted.  
It is not recommended to change either of those settings _unless you are sure what you are doing_.
The former is mostly used for backwards compatibility with the old non-macro tab.  

The latter is intended only for situations in which a user faces issues due to the plugin consuming too many system resources or the plugin not being scheduled frequently enough by the OS scheduler.  

![image](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/ca14a4eb-7e97-4950-9d2b-7798ec6070b1)

## Setup wizard

The setup wizard is shown when the plugin is used for the first time.  
It guides you through creating a first macro from a template:
* Switch to a scene when a window comes into focus.
* Run a timed sequence of scene switches.
* Show or hide a source based on audio activity.

You can open it again at any time using the "Open Setup Wizard..." button at the bottom of the General tab.
