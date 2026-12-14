The "Cursor" [macro](Macros) condition allows you to perform actions based on if the cursor is in a specified screen area, is currently moving, or a mouse button was clicked or is held down.   
The type of check can be selected at (1).  

![SelectType](https://user-images.githubusercontent.com/19472752/163792966-da3dfce1-b775-4f91-9338-f8efbd8c7ee6.PNG)

## Cursor position

This type of check can be useful in multi monitor setups to ensure the monitor you are currently working on is always visible.  
The current cursor position is displayed below the condition and it is also possible to show a frame to highlight the area you have currently selected.  

![126697009-888ea90e-18a6-40a9-955e-4383a8ce2dcb](https://user-images.githubusercontent.com/19472752/163792656-cd369ad4-7a2c-463f-a60c-a5ad15059cbe.PNG)

Instead of entering the coordinates manually you can click "Draw frame" and drag a rectangle on your desktop to select the region.  
Release the mouse button to apply the region, or press Esc or right-click to cancel.

## Cursor movement

This type of check could be useful to make sure to highlight the cursor if it is moving or automatically detect inactivity if the cursor has not been moved for a while in combination with [duration modifiers](Macro-duration-modifiers).

## Cursor clicked (Windows only)

This type of check can be used to detect if a mouse button was clicked since the last check.  
The button can be selected at (1).  

![Click](https://user-images.githubusercontent.com/19472752/209410720-1797bd0e-03a2-4111-b2ea-554e79b6e57e.PNG)

## Button is held down (Windows only)

This type of check returns true as long as the selected button is held down.  
Combine it with a [duration modifier](Macro-duration-modifiers) to check how long a button was held down.

## Supported buttons

Both click checks support:
* Left mouse button
* Middle mouse button
* Right mouse button
* Stylus tip
* Stylus barrel button

## Macro properties

The current cursor position is available as the [macro properties](Macro-properties#cursor) "Cursor position (X)" and "Cursor position (Y)".
