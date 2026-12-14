## When are my settings saved?
The settings are saved each time you close the advanced scene switcher's settings dialog window or if you are shutting down OBS.  
By default they are also saved when switching between macros on the Macro tab.  
This can be turned off in the macro settings ("Save settings when switching between macros"), which can help if saving is slow because of a very large scene collection.

External tools that modify the plugin settings in the scene collection file can ask the plugin to reload them using the [`AdvancedSceneSwitcherReloadConfiguration` websocket request](Websockets#reloading-the-settings).

## Where are the settings stored?

The settings of the advanced scene switcher are stored as part of the scene collection of OBS.  
So where ever your OBS installation is storing your scene collection data the plugin's settings are stored as well.  

An example for a Windows installation of OBS would be the following:  
`C:\Users\Admin\AppData\Roaming\obs-studio\basic\scenes\Untitled.json`

Important note:
The settings being stored in as part of OBS' scene collection data has the effect that if you start OBS without the plugin and close OBS the scene collection data will no longer contain any of the plugin's data.  

## How to create and import a backup of your settings
To back up your settings to a file click the "Export" button (1).  
The button can be found in the "Save / load settings" section of the [General tab](https://github.com/WarmUpTill/SceneSwitcher/wiki/General-tab-overview).  

You can import settings from a file by clicking the "Import" button (2).

![SaveLoad](https://user-images.githubusercontent.com/19472752/188225094-227806e4-1238-4f7e-aef6-b42b6ca3826e.PNG)

If you use multiple scene collections, you will have to export and / or import the settings for each collection separately.

## Automatic backups

The plugin automatically creates backups of the settings:
* A backup will be performed for the scene collection that is active when OBS is closed.
* One backup will be kept for each combination of scene collection name and plugin version.

The backups are stored in the `plugin-config/advanced-scene-switcher` directory.  
The exact location can vary based on your OS and OBS configuration.  
For example, on Windows you might find the backups under:  
`C:\Users\<Your Username Here>\AppData\Roaming\obs-studio\plugin_config\advanced-scene-switcher`
