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

![1705174779687](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/dd8a8373-0fd7-47c3-871f-1950478d94e1)

If you want to [import ](https://github.com/WarmUpTill/SceneSwitcher/wiki/Exporting-and-importing-individual-macros)the example you can use this code to do so:
Code:

```
AAATMnic7Vhbb9s2FP4rBLGHrbM9y2vSzm+Z4WAGmsWI0/RhCAZaoiUiFCmQVOrO0H/f4UW0lMRZthZ5GPxgQDp3nu87pKkdLkmqpMbTP3ZYkJLiKT6rjURpQURO0WcmMvkZpaQyNUUbmdY6yPAAV6TW4LAhXFP7pgjnlEeBFDMXBE+NquFd37FqvqXppVgZoky0y5Wsq/iWyfRuRY1hIoeqdljRnGlDVTQoiL6qxa+1MVK0oUG2tMU8kkImU+sPZN2pq2B5weFnFpuZFBkzTAp9DR7RQrXxr+kW6sSQr11uT+5ygqYWj3UfvQy0aS+JrygY7fMjoiiyZY96Hue2oOdcXMUj3Aw8kGepVUWbVcWZgeYtpXbvDubKwp2cvGsG4fn9eNzchgBzCOeDHPZ9dzqJvs6zxeg3ae7oF92hBHTAC8H7NjaqKzIyzzldPhTvW+DyppJzUmmatdgyeMKRiVzmLIVigD61ItbtQmZswyxtdtiwkv4JAbVRhAnj7DS1GRzD7gm32MeH8Qj05ktlHxtbM/Mu91Rp14ekAXFa0PTumhke+R2qmeLRG9y+XdGcbgGODcttBirIeu8AE2MY6QxMFRZs025qznWqKBVRX5ItK9lftglB4gayn//civzgxWa5Wj85tWdRcDeeUtg/Hah1P96+WB+yV2unM4NDWFVKplTrPVjJOHlFuNr0AZ1e49SLQHp+3UBZkj7J19A/14R7opgLPghZYo9aze9+D/ZgIeP4tddOgnohYPEsQ07O1xRpyqlLD8bQtxvfGousqMubTqPiXEHRp7aveUmFWWRbPB0CHrper4yCvTds0eOuCKjnJK5fS2I3B9E21MkuiEkLFwusNrAEcAQDyzkEZ4qVONOKk5T2dUEIh4sp8EFIXsDFkphivq0UgO1Wib9HCfoRTdAb9DP6Af2E3toNW9NZrY0sl0qW1X4gmKhq08rwGYTIBXI8szW2KEx9hIUztlUXkmedE4o9UuDhELpMFbJzNhw6+O+ZksI2/6YP/cfV/Gp5dXm++DC3YKZU0FVE146Hp/qgPa7t3m9oWUGYvTqxhPM4dHfKJgRcgMNCZHTbmaNkP0UPpvhrGJxy4ob+yOAjg78Bg2eOTq9I46U/N5Ar9UjjI43/I42TQDxn+/rb8Mxe4JSlp7tZfQWTv9t1/5s00/judnr73h2Z5lnij4+8/7/yfhx4P2yJ/w1Ir2Wt0icoH+RPlNZnvy2BhGVMWrfwraH9crAL1cLVhML1i1Xe3JXv2npBTSEzT8xugOgaL6X9AJ/iP7CSiJrw4PZorB5MaoNf3Nz40cRXzyzelgNwt/I+HdmlcrRwt3car/z27nJrRS3Ret+FHtxJNLkPbiH4htTcxAPP4iiePENf7nhw8/rXIdq/of/keNu51OFkNHk7mgxPkmF+erL+ZXNC3uPmb0mfhzM=
```