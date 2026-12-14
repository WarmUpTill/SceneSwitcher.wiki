# Variables

Variables allow users to simplify complex [macro](Macros#what-are-macros) setups.  
They each have a name and a value, which can be checked using the Variable condition and modified using the Variable action.  

For example, variables can be used in scene selections or scene item selections in place of scenes or sources.  
In this case the value of the variable will be used to find the corresponding scene or source.  

A common use of variables is to store [macro property](Macro-properties) values.

## Creating a new variable

A new variable can be added to a Variable condition or action by clicking on the "Add new variable" entry in the variable selection menu.  

![AddVar](https://user-images.githubusercontent.com/19472752/193638051-9c6c32d5-a6a8-4f1c-adeb-67ca42ebd873.png)

When selecting this entry a dialog will open in which you will have to enter the variable properties:  

![VarProps](https://user-images.githubusercontent.com/19472752/193638572-caca0856-cdca-4faf-b89d-ee28dcaf6d72.PNG)

 * Unique name for this new variable (1).
 * The current value of the variable (2).
 * What to do with the current value when closing OBS: (3)  
   * Don't save it, resulting in the value to be empty when restarting OBS. (a)
   * Saving it, resulting in the current value to be restored when restarting OBS. (b)
   * Setting it to a different value on OBS restart. (c)  

![VarSave](https://user-images.githubusercontent.com/19472752/193638337-d02b5241-8580-4c7f-a272-7e36d9280860.png)
## Modifying existing variables

![VarProp](https://user-images.githubusercontent.com/19472752/193638697-691d3980-5ca0-4917-9232-e6809b85c5da.png)

To modify the  properties of an existing variable simply select it in the drop down menu of a variable action or condition and click the marked gear symbol.
Next click the "Properties" entry and a dialog like described above will open in which you can modify the variable's settings.

The gear icon will also allow you to rename or remove existing variable.

## Variables tab

All variables are listed on the "Variables" tab.  
Here you can add, edit and remove variables and see their current value.  
The tab also shows:
* The save / load behavior of each variable.
* When each variable was last used and last changed. Hover over the "Last changed" column to see how often the value changed and its previous value.
* How many macros use each variable. Hover over the "Used by" column to see which macros these are.

You can search the list by name, by value, or both.  
Variables can also be shown in a dock using the "Add dock" option.

To find the macros using a specific variable on the Macro tab, use the "Variable" option of the [macro search](Macros#macro-list).

## Variable condition

![VarCond](https://user-images.githubusercontent.com/19472752/193638777-67d78b75-0742-4c0b-b714-66a2c1e7b401.PNG)

The Variable condition will allow you to test for various properties of the value of a given variable.  
It supports checking if the variable ...  
 * equals a given value.
 * is empty.
 * is a number.
 * is less / greater than a given number.
 * has changed.
 * equals, is less than, or is greater than another variable.

## Variable action

![VarAction](https://user-images.githubusercontent.com/19472752/193638988-9939ee0d-82af-4684-a1fa-76e942fbb8db.PNG)

The Variable action will allow you to modify the value of a given variable in various ways.  
It supports ...
 * setting, appending to, copying, or swapping values of variables.
 * in-/ decrementing the value of a given variable, rounding it, or evaluating a mathematical expression. (Assuming it is a valid number)
 * text operations, like substrings, find and replace, padding, truncating, trimming whitespace, changing the case, or getting the length.
 * JSON operations, like extracting a field, querying with JSONPath, accessing or getting the length of an array, or setting a field.
 * setting it to the content of a file or the value of an environment variable.
 * setting it to the current, previous or preview scene name, the current transition, or the name or number of scene items in a scene.
 * setting it to the current date and time, a date and time with an offset, a Unix timestamp, or the time since the last scene change.
 * generating a random number or selecting a random value from a list.
 * setting it to a [macro property](Macro-properties).
 * asking the user for a value (see below).

### Asking the user for input

The "Get user input" option shows a dialog when the action is performed and assigns the entered value to the variable.  
You can choose the type of input, for example plain text, a file or folder, a scene, a source, a variable, a selection from a list, or a "Yes / No" or "OK / Cancel" question.  
For "Yes / No" the variable is set to `yes` or `no`, for "OK / Cancel" it is set to `ok` or `cancel`. Closing the dialog counts as `no` or `cancel`.

## Waiting for a variable to change

The "Wait" action can wait until a variable meets a condition, for example until it equals a given value.  
Optionally a timeout can be configured, after which the macro continues anyway.

## Saving macro properties directly to variables

Many conditions and actions provide [macro properties](Macro-properties).  
Instead of adding a separate Variable action, you can enable "Assign outputs to variables" on the condition or action itself and select which variable each property should be saved to.

## Using variables

* Variables can be used in scene, scene item, and source selections of various actions and conditions.
  
  ![ExampleVar](https://user-images.githubusercontent.com/19472752/213017221-38777c61-8868-4928-aba5-ac960d18c8cb.PNG)

* Variables can be used in the text fields of various conditions and actions:
  
  ![ExampleVar3](https://user-images.githubusercontent.com/19472752/213018816-370ed169-391e-4b40-8789-f0a2846b26c8.PNG)

  The syntax to use variable in those text fields is `${variable name here}`.

* Variables can be used in most number based selections, e.g. duration or area selections.

  ![DurationVariable](https://user-images.githubusercontent.com/19472752/227712395-f8c5530a-8d3a-417b-9043-a8eea9a5f251.PNG)

  The default value will be 0.0 if a given variable is not a valid number.

### Variables as inputs for Macros

It is also possible to use variables as inputs when running macros via the `Macro` action type.    
You can specify which variables are accepted as input for a given macro in its settings dialog.  

![336950425-51911985-4010-4c9c-b402-2afcafb4caef](https://github.com/user-attachments/assets/2ab7240a-fa9c-4b1b-9438-cdea1a834fed)

## Example "Podcast"

The following example is intended to showcase how to set up [macros](Macros#what-are-macros) to automatically switch scenes in a podcast setting, with scenes focusing on a single person in case only single person is speaking and a separate scene in case multiple people are speaking at the same time.

The example will use the Variable "Next Scene" to indicate which scene the advanced scene switcher will switch to at the end of the check interval.  

### Setup

The following setup is assumed:  
 * Three audio input sources named "Guest 1 mic", "Guest 2 mic", and "Host mic".  
 * Four scenes are created named "Guest 1 scene", "Guest 2 scene", "Host scene", and "Wide scene".
   The first three represent a scene focusing on the guests or host respectively and the last one is used when more than one person is speaking at a time.

### Macros

Three [macros](Macros#what-are-macros) are created to set the variable "Next scene" to the respective scene if only a single person is speaking.  

This is achieved by using an [audio condition](Audio-condition) (1) to check the volume of the particular audio source and then setting the variable to the desired value using a [variable action](Variables#Variable-action) (2).  
Optionally one can add a [duration modifier](Macro-duration-modifiers) (3) to make sure the scenes are not switched to frequently.  

![G1](https://user-images.githubusercontent.com/19472752/193794441-c52f49f8-e46b-4108-a41d-638fb96589fd.PNG)

Similarly, the other two [macros](Macros#what-are-macros) are created using different sources and values for the variable.  

![G2](https://user-images.githubusercontent.com/19472752/193794978-b61e05b5-d9d9-4f9f-b77a-3a160f20005e.PNG)

![H](https://user-images.githubusercontent.com/19472752/193794984-ffb4e9dd-6973-4258-bc94-cadaa73ff99c.PNG)

To handle the case of multiple people speaking at the same time we use the "Macro" condition in combination with the option to check the states of other [macros](Macros#what-are-macros).  
In case of more than one of the other [macros](Macros#what-are-macros) being true we set the variable to the name of the wide scene.  

![W](https://user-images.githubusercontent.com/19472752/193795372-f23791a8-4571-4db8-bd4c-0744ff6edfb8.PNG)

Finally, we add a [macro](Macros#what-are-macros) that does the scene switching.  
To avoid unnecessary scene switches we choose to only run this [macro](Macros#what-are-macros) if the value of the variable changed using the [variable condition](Variables#Variable-condition).  

![SS](https://user-images.githubusercontent.com/19472752/193795600-e5745fac-b517-45f5-b56e-24b6ec5bbcf5.PNG)

Note that it is recommended that the [macro](Macros#what-are-macros) switching the scene is below the [macros](Macros#what-are-macros) setting the value for the "Next Scene" variable.  
Otherwise, the value of the previous interval will be used, which might lead to undesired effects.  

Without the use of a variable one would have to repeatedly add condition checks to make sure a scene switch did not already happen to avoid rapidly switching between in the same interval.  

## Example "Set variable to text source text"

This example shows how to extract the text displayed by a text source into a variable named "Text Source Text".  

The condition "Source" is used to assign the settings to the Text Source Text variable initially using the "Set to condition value" variable action. 
The value of the condition itself does not matter as it is combined with "Or" and "Plugin is running" which is always true.

Next two "Set to substring of current value" variable actions are used to extract the "text" value of the text source's settings.  

![TextSourceToVariable](https://user-images.githubusercontent.com/19472752/229356012-426a186d-e7ff-489f-be26-7e5ead51f42c.PNG)

## Example "Set up variables containing date / time data"

You can set up a helper macro like this to populate variables with the current date and time:

![1707002475935](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/2d4155cb-da00-4d02-83f7-03cde3ff654a)

You can [import](https://github.com/WarmUpTill/SceneSwitcher/wiki/Exporting-and-importing-individual-macros) this example using this code:

```
AAAVXnic7VhbbyI3FP4rlp/abaAMm220vG2zRIu0aVDIpqqqqDIzhxmLwR7ZHhYa8d97jj03GnVLSx4HgTT+zsXn8tmD/cw3Ijba8snvz1yJDfAJX4BjH4UD9iiMFMscLL/ghSgtClcit0AjI/Ic8gbQ6joTKm017FoW0x3Ed2rhhHENnhpdFs0o0fEap3NSpRjCMzeQSuvANAqZsPel+rl0Tis+caYM2JyieYHiTK60n8WyE1gm0yzHn5utrrVKpJNa2Qe0aDRM7f8Bdhgnx/nqfI9wPydKSvVS9iVgKI2PJgkRVUrt/EwYYBT28MjihgL6lomPeMgPF6FrH2ISNTqLIpcOizfX1o99TwvqbfT+3eGier56d3V4qhxM0V1w8s+2V9H7xnZElnWPPmm3hr3tcAIrEEC0fmoK1YWcTtMc5n+H2xL4eWOd56KwkDS+JT7yBDmJ9cp1KmOMBdlTGkFWtzqRK0mseeZObuAP9GedEVI5r2eBJvAE24qcWt88jIYod/uCHg8UsgwmWzDWlyE6IJyI/d3qV4C1lzXRhiAwqgcZFk6p2A0s2SUbjSbR28koYuPR+JK3SuNvaslUaQO09NrEPRT8B54bKEC066ksyPeduq/goFRX5n+m3Mn4OoN4XbstBHEEVfgQP+z4y4kcIv7XNm6rXQUTBkUPSe2+lvwS9qHfQBjeouMKnilMRCbM4/kSmIUc/LSojG1/DGlyHKly89hJutO46CeiRboB5WbJjk8GEY7L5cIZ3IqqHWvUheSf4BFkP+zmbR3e8Aq7FS7OvC/UWkmVoCEq0EJmTjNCvGqRixiOZRXIvkqX1e5wVa9kSm0LRepuvQ7zrmumi6rgI78ruGy6KwzY0En+HYvYD2zM3rC37Hv2IyOW4dq7Lq3Tm7nRm6JlklRF6WqMf0AXqWKeMxRj3YVJ8DDzyhR1pvOks2HLFwI+GGCVwTCH6Q4Gvu1babSi4j8et/zLYno/v7+7mX2eUjNjULBoukurO9D2on5V0VboYFOgm1YcEdFCHzzh9sSjA21i5zLyVivfoZ6SPSXPouTGE+lVOPlR7HtG9ow8l5H4wn8dPn7SZf/W7gl5NiEz4tHrvLWlKv3Joedkz8nzXtuBSa/CyoU/lPas7Fl5LivD9QayEs/f0Nzo0Bn8iaA6s6M7vupsbcW2Ug93GbASZe4ahhHP1fHR53SL8Mf0dP3qj8N/CKne1083aRbd6SYPYN0JBk+dCxQeDceXwzE//AVvTSre
```

## Using a MIDI device to control the volume of an OBS source

As a first step, create a new MIDI condition and select the desired device to read the input from.  
Next up, click the "Start listening" button and use the slider, knob, ... to figure out which MIDI messages the Advanced Scene Switcher has to check for.  

<img width="773" height="381" alt="image" src="https://github.com/user-attachments/assets/cdc46a17-cc1b-41c2-9ebf-a752642468d2" />

Once you have figured out which value is representing the volume range in the incoming MIDI messages click "Stop Listening" and set that field to `Any`.  
In the example below this is `Value(2)`.  

![Listen](https://github.com/user-attachments/assets/eff981a7-de75-4361-b90e-94f00332c175)

Finally, uncheck the "Clear message buffer when matching message was found" as we don't want to discard any volume change messages.  

Now let's add actions to read out the incoming values and use them to change the volume of a source.  
To read the value we need a `Variable` action.  
We want assign the `Value(2)` field to the variable of our choice so we configure it like this:

<img width="758" height="98" alt="image" src="https://github.com/user-attachments/assets/97776027-b00e-4093-953d-769462357112" />

Finally, we need an action of type `Audio` to change the volume of the desired source in OBS.  
You can click the highlighted button to use the variable you had previously assigned the MIDI value to.

<img width="779" height="152" alt="image" src="https://github.com/user-attachments/assets/8be8ab13-85c7-4945-a704-731fc05cc0f8" />

The final macro will look and behave something like this:  

![Example](https://github.com/user-attachments/assets/49fb71d5-0de6-4d93-802e-8217ff68ae50)

You can, if necessary, add another optional action step of type `Variable`, which scales the incoming MIDI values to a desired range.  
Here is an example if you would want to scale the `0` to `127` from the above example to `0` to `100`:  

<img width="761" height="100" alt="image" src="https://github.com/user-attachments/assets/dae295b2-2ada-40e6-a805-ab20d138ce0c" />
