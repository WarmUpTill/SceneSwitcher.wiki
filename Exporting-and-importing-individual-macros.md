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

## Limitations

If an imported macro is referencing scenes, sources, transitions, variables, or similar items, which do not exist in the scene collection, this information will be lost upon import. So, for example, an action switching scenes might no longer have a transition type selected if the particular transition type does not exist in the scene collection into which the macro was imported.