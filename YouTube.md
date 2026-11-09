The "YouTube" [macro](Macros) action and condition allow you to control the live broadcasts of your YouTube channel.  
For example you can automate the "Go Live" step, create new broadcasts, change the title or thumbnail while you are live, run ad breaks, send chat messages or react to chat messages, the health of your stream and the number of viewers.  

To use them you first have to connect your YouTube account.  
Have a look at the [YouTube connection setup](YouTube-connection-setup) page for details.  

## Broadcasts and streams

YouTube separates live streaming into two parts:
 * The **broadcast** is what your viewers see. It has a title, a description, a privacy setting and a status.
 * The **stream** is where OBS sends its video to. It is identified by the stream key.

A broadcast has to be bound to a stream to go live.  
The status of a broadcast is one of:
 * **Ready**: The broadcast is set up, but not visible to your viewers yet.
 * **Testing**: YouTube receives your video, but it is only visible to you in YouTube Studio.
 * **Live**: The broadcast is visible to your viewers.
 * **Complete**: The broadcast has ended.

## Selecting a broadcast

Both the action and the condition need to know which broadcast to work with.  

![Broadcast selection](images/YTBroadcastSel.png)

By default you select the broadcast from a list (1).  
The list shows the most recent broadcasts of your channel together with their status and scheduled start time.  
It is loaded when you click on the selection, so it can take a moment to appear.  

The button with three dots (2) offers other ways to determine the broadcast:
 * **Select from list**: The broadcast selected in the list described above.
 * **Selected in the OBS "Manage Broadcast" dialog**: The broadcast you selected or created in OBS itself, if your YouTube account is connected in the OBS stream settings. The YouTube connection of the plugin has to use the same channel.
 * **Bound to the OBS stream key**: The broadcast bound to the stream using the stream key entered in the OBS stream settings. Live broadcasts are preferred over upcoming ones.
 * **Enter ID or variable**: The broadcast with the given ID. The ID is the part after `v=` in the address of the broadcast, so for `https://www.youtube.com/watch?v=w4mAaIRXcOU` it is `w4mAaIRXcOU`. You can also use a [variable](Variables) here, for example to work with a broadcast created by the "Create broadcast" action.

## YouTube action

![YouTube action](images/YTAction.png)

First select the YouTube connection (1) and what should be done (2).  

### Start broadcast

Makes the selected broadcast visible to your viewers, which is the same as clicking "Go Live".  

OBS has to be streaming to the broadcast already, as YouTube only allows going live once it receives video.  
So make sure to start streaming before performing this action.  

If the broadcast was set up to be tested first, the action will move it to "Testing" first and waits up to 30 seconds for YouTube to confirm that, before going live.  
If YouTube rejects the request, the reason will be written to the OBS log.  

### End broadcast

Ends the selected broadcast.  

### Create broadcast

![Create broadcast settings](images/YTCreateBroadcast.png)

Creates a new broadcast on your channel.  
The settings are the same as in the OBS "Manage Broadcast" dialog:
 * **Title** and **Description**: Can contain [variables](Variables).
 * **Privacy**: Private, unlisted or public. New broadcasts are private by default.
 * **Category**: The category of the broadcast. "Default" keeps the category YouTube would choose.
 * **Thumbnail**: An optional image, either from a file or from a variable. See [Set broadcast thumbnail](#set-broadcast-thumbnail) for details.
 * **Latency**: Normal, low or ultra low.
 * **Schedule to start in**: Schedules the broadcast relative to the time the action is performed. If unchecked, the broadcast is scheduled to start right away.
 * **Go live automatically when video is received**: YouTube goes live on its own as soon as OBS starts streaming to the broadcast.
 * **End broadcast automatically when video stops**: YouTube ends the broadcast on its own as soon as OBS stops streaming.
 * **Enable DVR**, **360 video** and **Made for kids**: The same options as in YouTube Studio.
 * **Bind to the OBS stream key**: Binds the new broadcast to the stream using the stream key entered in the OBS stream settings, so OBS will stream to it.

The ID and title of the created broadcast are available as [temporary variables](Variables), so other actions of the macro can work with it.  

> **Note:** OBS does not know about broadcasts created by this action.  
> If your YouTube account is connected in the OBS stream settings, OBS will refuse to start streaming with the message "No Broadcast configured", until a broadcast was set up in its "Manage Broadcast" dialog.  
> To stream to a broadcast created by this action, use a stream key in the OBS stream settings instead of connecting your account.  
> See the [example below](#example-fully-automated-stream).  

### Set broadcast title and Set broadcast description

Changes the title or the description of the selected broadcast.  
This also works while the broadcast is live, so you can for example add the current game or segment to the title.  
Both can contain [variables](Variables).  

### Insert ad break

Starts an ad break of the given duration in the selected broadcast.  
The default duration is 30 seconds.  

Ad breaks can only be inserted while the broadcast is receiving video.  
Your viewers will only see ads if ads are enabled for your channel.  
If YouTube rejects the request, the reason will be written to the OBS log.  

### Set broadcast thumbnail

Uploads a new thumbnail for the selected broadcast.  
The image can come from two sources:
 * **File**: A PNG or JPEG image file.
 * **Variable**: A [variable](Variables) containing a base64 encoded image. The "Screenshot" action can save a screenshot to a variable in this format, so you can for example use the current scene as the thumbnail.

Images larger than 2 MB are converted to JPEG with a resolution of up to 1280x720 before they are uploaded.  
Custom thumbnails require a verified YouTube channel.  

Each upload uses 50 units of the [API quota](#api-quota), so avoid changing the thumbnail more often than necessary.  

### Send chat message

Sends a message to the live chat of the selected broadcast.  
The message can contain [variables](Variables).  
The message is sent as the YouTube channel of the selected connection.  

The broadcast needs an active live chat, so this does not work for broadcasts which have already ended.  
If YouTube rejects the message, the reason will be written to the OBS log.  

Each message uses 20 units of the [API quota](#api-quota).  

## YouTube condition

![YouTube condition](images/YTCondition.png)

Select the YouTube connection (1), what should be checked (2) and the expected value (3).  
 * **Broadcast status is**: Ready, Testing, Live or Complete.
 * **Stream health is**: Good, OK, Bad or No data. This is the health of the stream bound to the broadcast, as reported by YouTube.
 * **Current viewers are**: Compares the number of people currently watching the broadcast with the given value, using "less than", "equal to" or "more than". The value can be a [variable](Variables). YouTube only reports this number while the broadcast is live and the viewer count is not hidden, otherwise the condition is not met.
 * **Chat message received**: Checks if a matching message was sent in the live chat of the broadcast. See [Chat message received](#chat-message-received) for details.

The following [temporary variables](Variables) are available, depending on what is checked:

| Temporary variable | Available for |
|---|---|
| Broadcast ID, Broadcast title, Broadcast status | All checks |
| Stream health | Stream health is |
| Current viewers, Total views, Like count, Actual start time | Current viewers are |
| Chat message, Chat message ID, Message sent at | Chat message received |
| Author name, Author channel ID | Chat message received |
| Author is channel owner, Author is moderator, Author is member, Author is verified | Chat message received |

"Current viewers" is the number of people watching right now.  
"Total views" is the number of views the broadcast had in total, which keeps increasing after the stream when people watch the recording.  
These values are empty if YouTube does not provide them, for example if the broadcast is not live or the count is hidden.  

Except for chat messages, the condition can take up to 30 seconds to notice a change, as the information is requested from YouTube at most every 30 seconds to save API quota.  

### Chat message received

Enter the text the message has to match.  
By default this is the regular expression `.*`, which matches every message.  
If you disable regular expressions, the message has to be exactly the same as the entered text.  
The text can contain [variables](Variables).  

The "Author is ..." temporary variables are either `true` or `false`.  
You can use them to only react to certain users, for example by checking if "Author is moderator" is `true`.  

Some things to keep in mind:
 * Only regular text messages are checked. Super Chats, Super Stickers and membership messages are ignored.
 * Messages sent before the condition started to listen to the chat are ignored. The same is true for messages sent while the macro is paused.
 * Each check handles one matching message. If the macro only performs its actions when the condition changes, several matching messages in quick succession might only trigger it once.

> **Note:** Reading the chat uses a lot of the [API quota](#api-quota), about 1,800 units per hour.  
> The default daily quota is used up after about five and a half hours.  
> Pause the macro if you do not need it, as this also stops reading the chat after about a minute.  

## Example: Automating the "Go Live" step

If your YouTube account is connected in the OBS stream settings, OBS can create broadcasts which do not go live automatically.  
You then have to click "Go Live" in OBS once you are ready.  
The following macro does that for you as soon as YouTube reports a good stream health:  

1. In OBS click "Manage Broadcast" and create a broadcast with "Schedule for later" checked. This shows the "Enable Auto-start" option, which has to stay unchecked. Alternatively select an existing broadcast which does not start automatically.
2. Create a macro with a YouTube condition "Stream health is" "Good".
3. Add a YouTube action "Start broadcast".
4. For both, use the button with three dots to select "Selected in the OBS "Manage Broadcast" dialog".
5. Set the macro to only perform its actions when the condition changes, so the broadcast is only started once.

![Go live macro](images/YTExampleGoLive.png)

Then start streaming in OBS as usual.  

Note that the "Go Live" button of OBS does not know that the macro started the broadcast, so it might not reflect the current state.  

To [import](Exporting-and-importing-individual-macros) the macro, use this code and select your YouTube connection in the condition and the action afterwards:

```
AAAJTnic1VVLbxs3EP4rAs+WIVlupOhWy04jJG6MSG0PgVFQ5GiXFZdc8LG2Yei/Z0jug1KKHHwo0MMCy+E8vpn5ZvhKKsqMtmT57ZUoWgFZkt/0SIoGRlqNCq35yDoDtBqVQKUryQUpjPY1We6ptHBBauotbGgDN1DSRmhDlpNWmukYKiXIXsBKYIeVVlw4oZVdq4dzDcrCzdaIogBzrzk6m14QexD13TOwL2rjqHG9tnW6/pUlX/vftbvVaoge8JXauJUwzAt311DpadDNNVYefVQ9pFUAuFYODGoPsH+q9EqCZ8h+JpdYCvdSh98jhlHCxeo0YGyMP0Up1+ywAeeEKmywNVAIiz6z5KjiVGJKt6hKls54SGZ/CcX1E7YsXlyQktqvXt1457LkUPgQuvGjGGvovP1Md1ndS1GUEj+33g/92Ro/lNN0EbbwjOkQjEjahp/IY1ASsv7x7o8kw1t2EiQhapWG+CNqYBTSvjyx+BAA/cwkIg42oVhrjgqUN9aOI+fHQTgG2PNfrt/vxvM9vB9f8+lsvKDz+fjq3WK2m/PFdDFbkLOORfNEtz7gppbCYdcetBWJW98eW807BJG0/12pa/hH7Q7wYodWxHOE3RU4qSSztq65yOmikPBwLh4qFsfcQlGBcjnnmJaS1hZ4H7yh5p7WNSrcPdfIv+yqn5ZT5rBcFhCDojsZ7BJh+xJe5d4DpEesqQhpvmjv/C7QQupCsDgr3Js4rLgDxF6EsXglTlTwN2aFm4kKlWbKQkjTvnEMj1mVEOEkHhWwdCYbBgpGmyfhcHOZ0S1UGkHujKacUesipuj/us2EBEAS7YGvz85b4WRYs+SYeUgsRmnYvEE57tyPaeUuSdjDkfoVrlJIJRTwBGalvXJ5qnmirKTuHqylBSQImeArFPAcDFOX8lXtRLbydN0SZ3I8PnZr+f/DI9p2cPpfddR1/8hcsMyIug0YRtiIhjIcyvTnIkDvdPuWpfSSQNfduaIcPmjzSfBhM+xw72/1lx1u8ECTT2HQkzZDr4U2/dboztsBlit9tVNUyI32hrWc6WRJRaKVikCVNhWyAZNpTBejNvqfVMfZu8nwSmEduZcB62d68ny1FzymuVZvfigpv8FsD7ftQnizn7OxCLSGfkXbtDKFqr37kxoRqJe49Zi5IdPL2fzyajydXo2L2Z5Ngc735Pgdrg83NQ==
```

## Example: Fully automated stream

This example creates a new broadcast and goes live with a single macro, without using the OBS "Manage Broadcast" dialog.  

1. In the OBS stream settings select the "YouTube - RTMPS" service and enter the stream key from YouTube Studio, instead of connecting your account.
2. Create a macro with a YouTube action "Create broadcast".
3. Check "Bind to the OBS stream key" and "Go live automatically when video is received".
4. Add a "Streaming" action "Start streaming".

![Fully automated stream macro](images/YTExampleAutomated.png)

When the macro runs, the broadcast is created and bound to your stream.  
Once OBS starts streaming YouTube will go live automatically.  

If you want to go live at a later point instead, uncheck "Go live automatically when video is received" and use the "Start broadcast" action with "Enter ID or variable" and the "Broadcast ID" temporary variable of the "Create broadcast" action.  

To [import](Exporting-and-importing-individual-macros) the macro, use this code and select your YouTube connection in the YouTube action afterwards:

```
AAAID3iczVVLT+MwEP4rlc+k6oOl0NvSFm0FLGjbZQ+Iw9SZpt46duRHASH++47jNEkBceC0h1b2+JuZb555YTlwoy0b378wBTmyMZsYBIedldGQcrCuAyrtWAfG0T+95UJl7IhlRvuCjdcgLR6xArzFBezwHDewE9qwca+StjAGpERZC/gG+XaiVSqc0MrO1e1bBPDwsjQiy9Bc6xRLs3YritkT8hu1CLRqtHW6+M6jrfVP7aZaNd4Dv402biIM98LNdiA9BGwbMfFkI68pTQLBuXJoCN3Q/hT0woJlbB16XeLsnotwfCU3SrgyjB0aW/rvkzTVfLtA5yi5NugazIQlm63gqA4gKaQpQdnYGY9R7Y9QqX6kypUPR2wD9pdX5965VnAkvA3VeC+mHDpvr2DVyvtGZBtJPzdfN/VZGt+k0+w9LPGJwmHkkVUFP5CXTlmI+v3b7yijV37gJDKqQI3/DhjshLC7BxoXgdBnKiXjoBOSNU8JAOnO2qRs/SQIk5PeGaTDwVlyzEej5HjQ58nqFDDpD+AETmE0ODn+xt5UrFSP7VY7XBRSOKrarbYi9tb9Q4WcEYmI/hi0L/gP7bb4bJtSlPeS9j7BERLVqry2RU5nmcTbt+ImY/EeZyuOvsUsR+XaDci1lFBYTGsmOzDXUBQEmD0V1Iytp3p0DtuIt2WBPipYyaAXu7fO56BtveRHCRYh5mftnV+FHol82XjYK2NRWN3ZgqPCzuJROFoopjPFXBO83l8hmGr6Kpv0alGSPqbzN/elcDIsQUb+XXW+fq4WX2ghtNyIovIcCmLEDjilOJ5cydQ7XW2mGGcU6GJ/zyHFC20uRdrUeUVTvNQ3K5rH4OsylC2iOVnNtKl7YH+vuRLVjc9XCoRcaG94DLWWRYgkLVUSVdrktKkomJ3Z+yiM/hsTOjzpNTuHEpp6GbhewcEyqh7SMsy5+vLag/Scot1Oval28Rft8A24a7QWsqp6/3NPtz+j+67uHzGa1AtD3+APviUHGSB10r2LLxQrzTLWy6UabqEK7+7AiMAtOn9ocWP97nDUHST9/iDJhmveRxit2es/kk3NFg==
```

## Example: Update the thumbnail with a screenshot every 30 minutes

This example replaces the thumbnail of your broadcast with a screenshot of your stream every 30 minutes, so the thumbnail always shows what is currently happening on stream.  

1. Create a macro with a "Streaming" condition "Stream running".
2. Add a "Timer" condition with the "And" logic and a duration of 30 minutes. Leave "Automatically reset timer after duration was reached" checked, so the timer starts again after each update.
3. Add a "Screenshot" action of "OBS's main output" and save it to a variable, for example "Thumbnail".
4. Add a YouTube action "Set broadcast thumbnail" with the thumbnail source "Variable" and select the same variable.
5. Use the button with three dots to select "Bound to the OBS stream key" as broadcast.

![Update thumbnail macro](images/YTExampleThumbnail.png)

The timer keeps running when you are not streaming, so the first thumbnail is set up to 30 minutes after you started streaming.  
If you want a thumbnail right at the start, add the "Screenshot" and "Set broadcast thumbnail" actions to the macro that starts your stream as well.  

Custom thumbnails require a verified YouTube channel.  
Each update uses 50 units of the [API quota](#api-quota), so a 10 hour stream uses 1,000 units.  

To [import](Exporting-and-importing-individual-macros) the macro, use this code and select your YouTube connection in the YouTube action afterwards.  
The code also contains the "Thumbnail" variable.  

```
AAAMb3iczVdLb9s4EP4rBs9xYMWN7frWvLBGm9ao3d1DESxG5FjmWiIFknITBPnvOyT1smsERQ9FDgnE4Ty/eXD8zArgRls2//7MFBTI5uxbKcDhwG2rIlUg8wHu0TwNxqNBIVXl0LIzlhldlWy+gdziGSuhsriCPV7hFvZSGzYf1dQej4E8x7wl8C3y3bVWQjqplV2o5TEHcH+zNjLL0NxrgUGt3cny9hH5F7VyYFzLbZ0uP/Coa/NZuxutOuvev6027loaXkl3u4e8As/b57iuSEfRunTtHVwoh4a4O7dfZXpmXjP2Pkbn5LN7Kv3nC5lR0oUwCFMb7CdEFZrvVuicVJn1sgYzaUlnLzhQAnIK6YZY2dyZCqPYP1IJ/YPSFi7O2Bbs10pdVc71giPi0mfjZzJh6Cr7CdIe7luZbXP6c4tNl5+1qTo4TWNhjY8UDiOLrE74AT0YZT7qn+++RRrd8gMj0aOaqbM/AEM1SffnBxJ33qHXRILHXsaDtRDEAGJv7TDU/dATh8nlbDy+nE2H7yYp/ZtNYDhLL8VQTEX6fvOeTzaTlB1lLIjHcmsNrspcOsraUlsZa+v7Q815S05E7tNMTcL/0m6HT7ZLRTgHtxuAI0sUq3Htk5zOshyXx+QOsdDqFrMClevXHNd5DqVF0Rrfg7mHsiSG28eS6q931XbLYeXwPs17jArS3MvFgm0hvOhr9y49EKbSh2mdQaBBk5F0rjPJQ7eIyoR2pSkgN9I3xjNzssB/KS6SAKliV1n0gdrfbMSX0GiOOJIzRtDdGZqIJ5r7QFF0+KMH2kdsiVly/BxnKQupxUeqkY3MvIqISH8sOtkbL7qskzQib95ynjz6pstRMkr+YJZqhs7iKVXjk7qS49Fba7j47eFtsKDIfMXOk9koiFh6C7925P4z2eWGhrml/u7S2Cl9aB6/N9+t3CCqEAZFzVHhCnPkTUraPKm2HTioPT07HRe7J5iYbyRdGY4nxV4ipOtAJ2/o4c/QtUd/twS3jRbIVRl7jK2bHeZofL9lSJ905arUv4tQIzQdhfmtWsRWHujB6od0tESZwQ0WmthTo0FwsO4AQimaueQRR7E4Oq+lyxuMXfNNbYGUWlnWBv3bY+QeuB9y4csFByun6yUshhcJumzOBQi80+ajFN2TltLCstZfUlo92sEZuTlpzbRpn7vmvO7capfSVV0sSY92xPL36TrISasKgShtCvAksTeND6XR/0Wcx5NRt34RzqLKfSyf4GAvqy9EgGFxcg790hABcUVo7G5emWe/pIdvwd2jtZDFpNIkwXb3sHEXkKqsXINOrL2HnhqWnI+n5xfDJLkYZuMNTxCmm15fHfxY6CPr2/BDXaN+NuMGqpwMBe+9Ly//A7DxRqE=
```

## API quota

Every request to YouTube uses up some of the daily YouTube API quota, which is 10,000 units per Google Cloud project by default.  
With the built-in client, this quota is shared by all users of the plugin.  
Most requests cost a single unit, with these exceptions:
 * **Set broadcast thumbnail**: 50 units per upload.
 * **Send chat message**: 20 units per message.
 * **Chat message received**: About 30 units per minute, so 1,800 units per hour, for as long as the chat is being read. YouTube ends the connection to the chat about every 10 seconds and each new connection costs 5 units. Conditions reading the same chat share the connection.

So for example sending a chat message every minute during a 10 hour stream would use up 12,000 units, more than the entire daily quota.  

Conditions which are checked for many hours are the most likely to use up a large part of it.  
Apart from reading the chat, a condition uses between 2 and 6 units per minute, depending on how the broadcast is selected and whether the stream health or the current viewers are checked.  
So a condition checked during a 10 hour stream uses between 1,200 and 3,600 units.  
Conditions checking the same broadcast share their requests.  

If you plan on excessively using YouTube functionality, it might be worth to [use your own Google Cloud project](YouTube-connection-setup#using-your-own-google-cloud-project), so the full quota is available to you alone.  

If the quota is used up, the YouTube connection will pause all requests for 15 minutes and a warning will be written to the OBS log.  
The quota is reset every day at midnight Pacific Time.  
