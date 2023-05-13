A precondition for this setup to work is that you have created an empty scene, which will be used for the fade from / to black at the start and end of your recording.  
In the below example this scene will be called `Black screen scene`.  

After you have set up your `Black screen scene` you will have to [create two macros ](Macros#creating-a-new-macro) - one for starting the recording and one for stopping the recording.  

* The macro to start the recording will have to be configured similar to this:  

  ![RecordStart](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/8c5bab32-2b47-4aa1-acd2-394e774c4ce7)

  (1) Add a hotkey condition to the macro and chose name of your liking for the hotkey.  
  (2) Add a scene switch action, which will be used to prepare for the fade in from black by switching to the `Black screen scene` before the recording is started.  
  The Cut transition type is used to make sure this transition happens immediately.
  (3) Next add an action of the type "Recording" and configure it to start the recording.  
  (4) Add another scene switch action, but this time select the scene on which you wish to start recording on and set the transition type to "Fade" with the desired duration to achieve the fade from black effect.  

* To stop recording set up a macro similar to the following example:  

  ![RecordStop](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/2db76bc6-0bcf-4313-af8d-0cbeb0546f3c)

  It is based on the same concept used for macro start the recording by using the `Black screen scene` to achieve the fade effect.  
  (1) Add a hotkey condition to the macro and chose name of your liking for the hotkey.  
  (2) Add a scene switch action to transition to the `Black screen scene` and set the transition type to "Fade" with your desired duration.
  Make sure that "Wait until transition to target scene is complete" is checked to ensure that before continuing with the next action the scene transition has to complete.  
  (3) Finally add an action to stop the recording.
