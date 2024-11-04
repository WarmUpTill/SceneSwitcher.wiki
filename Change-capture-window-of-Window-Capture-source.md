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

As OBS uses the `'` and `#` characters internally to [separate those values](https://github.com/obsproject/obs-studio/blob/24ea5570876f86710812a7a7303497d708adbec0/libobs/util/windows/window-helpers.c#L8-L44), you will have to perform some additional "find and replace" operations if your window title can contains those characters.  

![image](https://github.com/user-attachments/assets/e8fab4f1-19ae-48a8-8501-4cdba1f11fe0)

If you want to [import ](https://github.com/WarmUpTill/SceneSwitcher/wiki/Exporting-and-importing-individual-macros)the example you can use this code to do so:

```
AAAiYHic7VnbbuM2EP0VgulDu7VT2wm2G78lXgc1kGzcOJs+dBcFQ40lIjIpkJTXqeF/Ly8SJfmSTVo0bVMHCGAPORedOXMoS0s8I1QKhfu/LjEnM8B9fJprgWhCeAzoC+OR+IIoyXQOaCporgobbuFYijzD/SlJFbRwRnIFEzKHM0jInAmJ+53CWtsjSZpCGgyCD1wi3NcyN9/VPcuGC6BXfKKJ1GGf0iI7pZoJrkbTD0K/F7yKavMmQuoBkzRnejgnaU7s3vqOQW5izAaCR8wuDRKg9yOuQZrdYR99dNMS28hQ+9A57J2s/bWwfsjs0sqk5Uw7FOYglauna6yRoPcT0JrxWNlYEmKmTI5QRULUdc7Pcq2tiwfG2MYWyg2rwUnn6oLc1VBNWJyk5l+PpuFa1I3MK8hkGf8GFqZEbPLholkNu8uJ7ZVsrn30NrNKG0l8RcWmKj8iEpAt+7DhcW4LeszFVWx9LG6jyBL0/e1k0n4yTRvgO7p7JoU8kyxl2jRgLBTztDHDkNmh6B7/uGqVnzvdt6vPRYShqclH2e188u44OHesZ9non4S+hwfVnBxvNN6fA9p1kxZxnMJ43Vzh6PIqiGfAdZ1dVKQpyRREJWfCLDQ5Q+s2fPmAUvfRQMYs5gHNVMSMOlJHuXRTdikiNmWWv0us2Qx+M0UpLQnjnvwKbJVq+/x0vjYvxkztGN4wnQaZKKrp48M3uPx2DTEsTE+nLLYZgJO7ysEIj2a1QRdZAZpNO83TVFEJUAnGjCzYjP1uUSssjlTN/OfW5PUroOtq/cUtezoX7tpzG/tPO2qtVNIX60M2aq2T+e/sdyYFBaWqhhv6v2DLy/RFhxvgyyc1+nHszOgQ+tS5WT9EngXknEjmCmwVlYbGlCsf/LHrSYO043m12iuWR9wAyCLk7OkdIAUpuEvA9niUtx5eyzCez24fRz3IhsHibau8/FG0wP22abPK7yZaGiSKQziE6daDVLvMoNRz1Te5Zo2JVUhedtPZLommicu4PfrUwOHG5LEB2TrNxtHUZZLZAUTmkLAWlzZLCYXmWmE0p4VO8E5uPWEwZ0Qnw0UmDWsdrvhb1EXfox56g47Qd+gHdIxrFBpLMcsqdWA8y3Vpw6cmRMyRQ8XWWFKh7yOM3GZbdSLSqHbfwDYWcLsN9vYFWdFptx0H50wKbtt92+Tfx8nwenx9dT66GFpGUeAwCRSzc+5b0ypvEy3DNcwyE6Za7lrWL9y25rHROIRd8JFxHvEIdjIgYrLM3nEUN1S7AB6bRu0gW0aiyGwykmxKOuoZnhMFN2Xdz5HOFx15mhKntPuR34/8axn5Qcnp/dxvzv3Y390gB+t+7vdz/1+e+27B/pLMr2Lgix9zjXmfAJE0QYRHgUqf8MEnjKZCoquzCWIWf05SBJwKW98/9iPgm2U90KofvrtbDfu9LkGr5wrJyavVkYN18Tjo9fZa8Ze1olNoRbsUi/+fUPT3QvGahKK/IRRHp3uh2AvFCz86GNg3HtKOt6vl36sEnVerBPufHnuVeGGVUCKXdItGFPYtMDblwgYixZX3Srei0PIF8zIgG4GikmV+u2uIo8Al6EREHrp6gOAanv02A/hSsCMzz0lauG3o0Jq0rfCfIkJA31+Ju/Oy3L0Ukfev2a6ko7N7VwvhBa/yb1rdNZdkdja7bV4zLNfALu/NFJkXoYqEU5KnOjzEsVzhW58LPd1x52nw7BDls+ivOYYXaD/nkEOBUYAedw977w67ePUH9TmrPg==
```