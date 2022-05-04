To automatically switch scene if a game capture's target window no longer exists (e.g. to avoid accidentally recording an empty scene) you can use [macro](Macros) containing the "[Video](Video-condition)" condition and the "Switch scene" action.  

The [video condition](Video-condition) supports to check whether or not a given video source has any valid video output.  
This can be used in combination with the "Switch scene" action to switch to your desired scene to fall back to in this case.

![NoOutput](https://user-images.githubusercontent.com/19472752/166659344-d524d023-5f2a-4cd1-8da1-3eff7572e849.PNG)

