## Section list

The General tab has the following sections:  
* [Status](General-tab-overview#Status)
* [General behavior](General-tab-overview#General-behavior)
* [UI settings](General-tab-overview#UI-settings)
* [Save / load settings](General-tab-overview#save--load-settings)
* [Match behavior](General-tab-overview#Match-behavior)
* [Transitions](General-tab-overview#Transitions)
* [Priority](General-tab-overview#Priority)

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

This section allows you to control if more verbose logging should be enabled at (1), which might be helpful when [diagnosing issues](Troubleshooting).  
Having this option enabled will however massively increase the size of the log files produced by OBS.  

On some setups not all dependencies for all features are available.  
In this case, if (2) is checked, a warning is displayed when opening the settings window.

<img width="957" height="127" alt="image" src="https://github.com/user-attachments/assets/1818f111-6ba5-4b18-a470-99b53a98e592" />

## UI settings

You can enable saving and of the window position and size at (1) in case you always want the settings window to be opened up in the same location instead of wherever the OBS window is located at.  

You can enable system tray notifications about the status of the plugin at (2).  
Those will display a message if the plugin was started or stopped.  

If you don't buttons being highlighted by a green flashing animation you can disable this functionality at (3).

Some drop down menus in the macro section allow you to filter the available options by typing into the drop down menu selection field.  
As some people prefer to only work with their mouse and this feature reduced the clickable area the option at (4) was introduced to disable this functionality.  

Usually the macro search bar is only displayed if at least 10 macros exist.  
If this option (5) is enabled the macro search bar will always be displayed.  

Unticking the checkbox at (6) will show the outdated tabs.  
It is highly discouraged to work with those tabs as development for them has stopped and they will be removed at some point in the future.  
All of their functionality can be represented via macros.  

<img width="957" height="226" alt="image" src="https://github.com/user-attachments/assets/dcd4a0cc-df9e-4f4e-a3fb-b88a514b607b" />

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
