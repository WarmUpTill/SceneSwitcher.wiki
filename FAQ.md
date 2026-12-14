
# Frequently asked questions:

Installation

<details>
  <summary>How do I install this plugin?</summary>

  ***
  Installation instructions can be found [here](https://github.com/WarmUpTill/SceneSwitcher/wiki/Installation).  
  ***

</details>


<details>
  <summary>Where did all my settings go?! I updated to OBS 28 and the tabs are all gone!</summary>

  ***
  Uncheck the following checkbox on the General tab.  
  ![Hide](https://user-images.githubusercontent.com/19472752/200110831-02c6dce9-4f20-4c91-be41-e8d9fdebcb55.PNG)
  ***

</details>

<details>
  <summary>Where did all my settings go?! I updated to OBS 28 and they're all wiped out!</summary>

  ***
  The settings are saved as part of the scene collection.
  What likely happened is that you updated to OBS 28 first, the now incompatible plugin version failed to load, and you closed OBS, causing OBS to overwrite the scene collection data without any data of the advanced scene switcher.

  If you have backed up your scene collection data or [exported your settings to a file](Saving-and-loading-settings) previously you can use those files to restore the settings. 
  *** 
</details>


<details>
  <summary>I have set everything up, but nothing is happening! Why is the plugin is not doing anything?!</summary>

  ***
  Make sure the [plugin is started](Starting-and-stopping-the-plugin).  
  In case the plugin is active use these [visual guides](Troubleshooting#visual-indicators-of-macro-activity-and-status) to narrow down which part of your macros is not working as expected.
  ***
  
</details>


<details>
  <summary>What is a macro and how do I create one?</summary>

  ***
  Have a look at this [wiki entry](Macros) for an explanation [what macros are](Macros#what-are-macros) and an example [how to create a macro](Macros#macro-tab-overview).
  ***
  
</details>

<details>
  <summary>In which order are macros executed?</summary>

  ***
  The macros are executed from the top to the bottom of the macro list.  
So assuming you have the following macros set up and all their conditions are met ...

![image](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/cabc4e33-802e-4063-a802-79d88ced24a5)

... first the actions of `Macro 1` would be executed, followed by `Macro 2`, and finally `Macro 3`.
  ***
  
</details>

<details>
  <summary>In which order are macro conditions evaluated?</summary>

  ***
  The conditions are checked from the top to the bottom.  
So assuming you have the following conditions set up in a given macro ...

![1710329364264](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/d6dc77bd-dfdc-4fc7-8670-5d358ffa5325)  

... they would be evaluated as `(((Scene) or File) and Audio)`.
  ***
  
</details>

<details>
  <summary>I forgot the password to open the settings window. What can I do?</summary>

  ***
  The [settings lock](General-tab-overview#general-behavior) only prevents accidental changes.  
  The password is stored as plain text in the scene collection file, in the `settingsLockPassword` field of the plugin's settings.  
  Close OBS before editing the file, then set `settingsLockEnabled` to `false` or look up the password there.  
  See [Saving and loading settings](Saving-and-loading-settings#where-are-the-settings-stored) for the location of the file.
  ***

</details>

<details>
  <summary>OBS asks whether to keep the plugin stopped when starting. Why?</summary>

  ***
  OBS did not shut down cleanly the last time, for example due to a crash or freeze.  
  If one of your macros caused this, keeping the plugin stopped lets you fix the macro before it runs again.  
  This question can be turned off on the [General tab](General-tab-overview#general-behavior).
  ***

</details>

<details>
  <summary>Where do I report issues, bugs, or feature requests?</summary>

  ***
  You can report them on [GitHub](https://github.com/WarmUpTill/SceneSwitcher/issues/new/choose) or in the [OBS forums](https://obsproject.com/forum/threads/advanced-scene-switcher.48264/).
  ***
  
</details>