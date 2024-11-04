This example will provide you with a macro which automatically changes the settings of a Window Capture source to capture the focus window.  
This will only work on Windows.  

The Window Capture source stores the information about which window to capture based on a combination of the title of the window to capture, the process name, and also the window class.
So for example, this `[powershell.exe]: Window PowerShell` value in the settings dialog of the Window capture source ...

![1705172451440](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/c02ace0e-6ee8-41ff-816e-ad1324136df1)

... is represented by the string `Windows PowerShell:ConsoleWindowClass:powershell.exe` in the settings.

You can test this by clicking the "Get current settings" button in the "Source" source while a Window Capture source is currently capturing a window:

![1705172563229](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/42bcf4a8-4d5b-4794-8655-bfa40974d9b6)

So you will have to create a macro, which has a Window and Process condition, to get the window title, window class, and process name.  
Those values will have to be assigned to variables and combined to match the format expected by the Window Capture source.  
Finally you can set the setting named `Window` to the constructed string using the "Source" action.  

![image](https://github.com/user-attachments/assets/78794df3-97b9-4755-8bae-fe843fe791f7)

If you want to [import ](https://github.com/WarmUpTill/SceneSwitcher/wiki/Exporting-and-importing-individual-macros)the example you can use this code to do so:

```
AAAiN3ic7Vlbb9s2FP4rBLOHrbMz2wm6xm+J62AGmsaL0+xhLQaGOpaIyKRAUq5Tw/99vEiU5EuadFjWBQ4QwD7kueg733coS0s8I1QKhft/LjEnM8B9fJprgWhCeAzoM+OR+IwoyXQOaCporgobbuFYijzD/SlJFbRwRnIFEzKHM0jInAmJ+53CWtsjSZpCGgyCD1wi3NcyN9/VHcuGC6CXfKKJ1GGf0iI7pZoJrkbT90K/FbyKavMmQuoBkzRnejgnaU7s3vqOQW5izAaCR8wuDRKgdyOuQZrdYR99cNMS28hQ+9A57J2s/bWwvs/s0sqk5Uw7FOYglauna6yRoHcT0JrxWNlYEmKmTI5QRULUVc7Pcq2tiwfG2MYWyg2rwUnn6h25raGasDhJzb8eTcO1qGuZV5DJMv41LEyJ2OTDRbMadpcT2yvZXPvgbWaVNpL4iopNVX5EJCBb9mHD49wW9JCLq9j6WNxGkSXo25vJpP1omjbAd3T3TAp5JlnKtGnAWCjmaWPEkFlRdI9/XbXKz53u69WnIsLQ1OSj7HY+eXMcnDvWs2z0b0Lfwb1qKscbjfengHbdpEUcpzBeN1c4urwK4hlwXWcXFWlKMgVRyZmghSZnaN2GL+5R6j4ayJjFPKCZiphRR+ool05lFyJiU2b5u8SazeAvU5TSkjDuya/AVqm266fzNb0YM7UyvGY6DWOiqKaPD1/h8tsVxLAwPZ2y2GYATm4rBzN4NKsJXWQFaDbtNE9TRSVANTBmZMFm7ItFrbA4UjXzn1uTn18BXVfrH27Z07lw157b2H/aUWs1JX2xPmSj1jqZ/81+Z1JQUKpquKH/M7a8TF90uAG+fFSjH8bOSIfQx+pm/RB5EpBzIpkrsFVUGhpTrrz3x64nDdKO59Vqr1gecQMgi5Czp7eAFKTgLgHb41HeeHgtw3g+u3kY9TA2DBavW+Xlj6IF7rdNm1V+O9HSIFEcwiFMtx6k2mWEUs9V3+SaNSZ2QvKym852QTRNXMbt0acGDieThwSyVc3G0dRlklkBInNIWItLm6WEQnOtMJrTQid4J7ceIcwZ0clwkUnDWocr/hF10c+oh16hI/QT+gUd4xqFxlLMsmo6MJ7lurThUxMi5sihYmssqdD3EUZus606EWlUu29gGwu43QZ7+4Ls0Gm3HQfnTApu233T5N+HyfBqfHV5Pno3tIyiwGESKGZ17lvTKm8TLcM1zDITplruWtYv3LbmsdE4hF3wkXEe8Qh2MiBisszecRQ3VHsHPDaN2kG2jESR2WRGsinpqGd4ThRcl3U/ZXQ+q+RpStyk3Ut+L/mXIvlByem97jd1P/Z3N8jButf9Xvf/Z913C/aXZH4Rgi9+zDX0PgEiaYIIjwKVPuKDjxhNhUSXZxPELP6cpAg4Fba+/+xHwA/LeqBVP3x3txr2e30ErZ46SE5e7Bw5WB8eB73eflb841nRKWZFuxwWL2ZQfJ8PAfb6/0b99zf0f3S61/9e/8+s/4F9kSGtvF0t3+8k6LzYSbD/RbGfEs88JZTIJd0yIwr7Fhib48IGIsWV90q3otDyvfEyIBuBopJlfrtriKPABehERB66eoDgGh7pNgP4UrAjM89JWrhtzKG10bbC30SEgL6/EvfLy3L3QkTev2a7lI7O7hUshPe2yr9AdddcktnZ7LZ5zbBcA7u8N1NkXoQqEk5JnurwbMZyhW993PN4x52nwZNDlI+Yv+YY3ov9nkMOBUYBetw97L057OLV31OEnSU=
```