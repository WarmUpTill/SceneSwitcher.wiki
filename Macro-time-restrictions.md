Most macro conditions can optionally be expanded upon with a **time restriction**.
To add a time restriction to an existing condition click the small clock icon next to the condition type.  
![](https://obsproject.com/forum/attachments/addtimerestriction-png.78716/)  

There are three types of time restrictions:

* "For at least X amount of time" will result in the condition to only return true if it was true for at least X amount of time.
For example, assuming you just switched to scene "A", the following condition will return false for the first three seconds.
Three seconds after the scene switch and as long as the current scene is "A" the condition will return true.  
![](https://obsproject.com/forum/attachments/atleast-png.78184/)  
* "For exactly X amount of time" will result in the condition to only return true at the moment the underlying condition - ignoring the time constraint - was true for the specified amount of time.
For example, assuming you just switched to scene "A", the following condition will return false for the first three seconds.
Three seconds after switching to scene "A" the condition will return true.
Afterwards it will once again return false.  
![](https://obsproject.com/forum/attachments/forexactly-png.78185/)  

* "For at most X amount of time" will result in the condition to only return true for at most X amount of time, after which it will return false.
If the condition - ignoring the time constraint - will return false the time restriction will be reset.
For example, assuming you just switched to scene "A", the following condition will return true for the first three seconds the scene is active.
After three seconds have passed and the scene is still active the condition will then return false.
If you should switch to a different scene and switch back to "A" the condition will once again return true for the first three seconds of "A" being the active scene.  
![](https://obsproject.com/forum/attachments/atmost-png.78191/)  