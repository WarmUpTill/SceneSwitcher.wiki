Exporting / importing individual macros can be useful if you want copy individual macros across different scene collections or OBS instances.

## Workflow
First mark the macros you want to export and right click in the macro list to select the "Export" functionality.  

![Export1](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/86654f77-b6d5-46f6-937a-452b2de7b330)

Now copy the contents of the dialog that pops up, which will contain the information about the selected macros.  

![Export2](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/ea345428-3673-4a26-8703-3dd128078b4b)

In the scene switcher instance / scene collection you want to import the macros in right click anywhere in the macro list and select "Import".  

![Import1](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/fc3132de-8ff8-4d48-8e2c-8cfdac3c5171)

Now paste the content you copied earlier in the dialog that opened up and click OK.  

![Import2](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/9d33e359-e9c2-43e5-bc99-60f575f727f4)

The macros will now be added to your macro list.  
In case a name conflict with an already existing macro comes up you will be asked if you want to rename the new macro or skip its import.

## Exporting additional content

The export dialog can include more than just the macros.  
Under "Export Additional Content" you can select:
* Variables. Variables used by the exported macros are selected by default.
* Action queues.
* HTTP servers.
* Twitch connections.
* Websocket connections.

These are imported together with the macros.  
Note that the exported data might contain sensitive information, such as connection passwords or tokens, so be careful when sharing it.

Check "Use plain text" to export readable JSON instead of the compressed export string.

## Import prompts

When sharing macros with other people, some values, like scene names, sources or file paths, often only exist on your setup.  
Click "Define import prompts..." in the export dialog to mark such values as replaceable.  
For each value you can set the prompt shown to the person importing the macro, the type of value (for example plain text, a scene, a source, a file or a selection from a list) and a default value.  

When the macros are imported, a dialog asks for each of these values and replaces them in the imported macros.  
Fields left empty are imported as empty values.

## Limitations

If an imported macro is referencing scenes, sources, transitions, or similar items, which do not exist in the scene collection, this information will be lost upon import. So, for example, an action switching scenes might no longer have a transition type selected if the particular transition type does not exist in the scene collection into which the macro was imported.