Welcome to the Advanced Scene Switcher wiki!

The Advanced Scene Switcher is an OBS Studio plugin to automate tasks in OBS.  
It can react to almost anything happening in OBS or on your computer and perform actions in response, from switching scenes to controlling sources, recordings, and other programs.

![](https://github.com/user-attachments/assets/ffab9198-970c-4a64-892d-d6e81533b874)

## Getting started

1. [Install the plugin](Installation).
2. Open the settings window via **Tools -> Advanced Scene Switcher**.  
On first use the [setup wizard](General-tab-overview#setup-wizard) helps you create your first macro.
3. Learn [what macros are](Macros#what-are-macros) and [how to create one](Macros#creating-a-new-macro).
4. Make sure the [plugin is started](Starting-and-stopping-the-plugin), otherwise your macros will not do anything.

## What can it do?

Automation is built using [macros](Macros): when a set of **conditions** is met, a list of **actions** is performed.

Some examples of what conditions can check:
* The active window or running processes
* Audio levels of sources
* The content of a video source, including text recognition and pattern matching
* The date and time
* Hotkeys, MIDI devices, Stream Deck keys or the mouse cursor
* Streaming, recording and replay buffer state
* Twitch events like new followers, subscriptions or chat messages
* Messages received via [websockets](Websockets), HTTP or MQTT

Some examples of what actions can do:
* Switch scenes and transitions
* Show, hide, move or change sources and filters
* Start or stop streaming and recording
* Change audio volume or play sound files
* Run programs, send HTTP requests or websocket messages
* Control other macros, repeat actions in a [loop](Loop-action) or run them in a [sequence](Sequence-action)

See the [full list of conditions and actions](Macros#what-are-macros).

## Going further

* [Variables](Variables) store values and let macros share information.
* [Macro properties](Macro-properties) give access to values provided by conditions and actions, like the current scene or the text found by OCR.
* [Duration modifiers](Macro-duration-modifiers) check how long a condition has been true.
* [Macro docks](Macro-docks) let you run and pause macros directly from the OBS main window.
* [Websockets](Websockets) let external tools trigger macros and control the plugin.
* [Scripting](Scripting) lets you write your own conditions and actions in Lua or Python.
* [Exporting and importing macros](Exporting-and-importing-individual-macros) makes it easy to share macros with others.

## Example guides

A few popular guides to get ideas from:
* [Show webcam only when speaking](Show-webcam-only-when-speaking)
* [Automatically cycle through a list of scenes](Automatically-cycle-through-a-list-of-scenes)
* [Hotkeys to control a counter in a text source](Hotkeys-to-control-counter-in-text-source-(e.g.-death-or-win-counter))
* [Show text source with latest Twitch follower](Show-text-source-with-latest-Twitch-follower)
* [Detect elements on screen and hide them automatically](Activate-overlay-to-hide-parts-of-the-screen)

More can be found in the "Example guides" section of the sidebar.

## Need help?

* Check the [frequently asked questions](FAQ).
* Use the [troubleshooting tips](Troubleshooting) to find out why a macro is not working as expected.
* Learn [where your settings are stored and how to back them up](Saving-and-loading-settings).
* Report issues or request features on [GitHub](https://github.com/WarmUpTill/SceneSwitcher/issues/new/choose) or ask in the [OBS forums](https://obsproject.com/forum/threads/advanced-scene-switcher.48264/).
