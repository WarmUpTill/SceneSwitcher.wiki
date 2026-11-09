The [YouTube](YouTube) action and condition need permission to access your YouTube channel.  
This permission is granted via a YouTube connection.  

Official releases of the plugin include a built-in OAuth client, so you can connect your YouTube account without any further setup.  
In some cases you need to [use your own Google Cloud project](#using-your-own-google-cloud-project) instead.  

## Connecting your account

1. In a YouTube action or condition open the connection selection and select "Add new connection".  
   Once you have added a connection, you can also manage your connections on the "YouTube Connections" tab of the plugin settings.
2. Leave "Use OAuth credentials of my own Google Cloud project" unchecked.
3. Click "Connect Account". Your browser will open and ask you to sign in with Google.  
   If your channel belongs to a brand account, select the channel there.
4. If Google warns that it "hasn't verified this app", click "Advanced" and then "Go to ... (unsafe)".
5. Allow the requested access to your YouTube account.
6. Your browser will show "Authentication successful!" and the dialog will show the name of your channel.
7. Click "OK".

![YouTube connection dialog](images/YTConnectionDialog.png)

You have 120 seconds to complete the steps in your browser.  
The remaining time is shown in the dialog.  

Your YouTube channel also has to be enabled for live streaming.  
If you have never streamed on that channel before, YouTube might ask you to verify your channel first, which can take up to 24 hours.  

## Using your own Google Cloud project

All users of the built-in client share its daily [YouTube API quota](YouTube#api-quota).  
You need the OAuth credentials of your own Google Cloud project, which you can set up for free, if:
* You run into the quota limit, for example because conditions are checked for many hours.
* Your build of the plugin does not include the built-in client, for example if you compiled it yourself or use a build of a pull request from a fork.

This is a one time setup and takes around 10 to 15 minutes.  

### Creating the OAuth credentials

Google changes the layout of the Google Cloud Console from time to time, so the names of the menu entries might differ slightly from the ones mentioned below.  

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and sign in with your Google account.
2. Create a new project using the project selection at the top of the page. The name does not matter, for example "Advanced Scene Switcher".
3. Open "APIs & Services", then "Library", search for "YouTube Data API v3" and click "Enable".
4. Open "Google Auth Platform" (also called "OAuth consent screen") and click "Get started".
   * Enter an app name, for example "Advanced Scene Switcher", and select your email address as support email.
   * Select "External" as audience.
   * Enter your email address as contact information and accept the policy.
5. Open "Audience" and click "Publish app", so the publishing status changes from "Testing" to "In production".  
   **This step is important.** While the status is "Testing", the connection stops working after 7 days and you have to connect your account again.  
   Publishing does not make anything public. It only allows Google accounts other than test users to use your credentials, and the only one doing so is you.
6. Open "Clients" (or "Credentials") and create a new OAuth client ID.
   * Select "Desktop app" as application type.
   * The name does not matter.
7. Copy the client ID and client secret, or download them as JSON file.

![APIs and services menu](images/ConsoleAPIAndServices.png)

Keep your client secret to yourself, as others could use it to use up the API quota of your project.  

### Connecting with your own credentials

Follow the steps of [Connecting your account](#connecting-your-account) with these differences:
* In step 2 check "Use OAuth credentials of my own Google Cloud project" and enter the client ID and client secret.  
  If your build does not include the built-in client, the checkbox is not shown and the client ID and client secret always have to be entered.

  ![YouTube connection dialog with own credentials](images/YTConnectionDialogOwnCredentials.png)

* In step 4 Google will always warn that it "hasn't verified this app". As this is your own project, click "Advanced" and then "Go to ... (unsafe)".

Connections which were set up with your own credentials keep using them.  

## Managing connections

The "YouTube Connections" tab of the plugin settings lists all connections and whether they are still valid.  
Removing a connection there also revokes the access of the plugin to your YouTube account.  
You can also revoke the access at any time on the [permissions page of your Google account](https://myaccount.google.com/permissions).  

If a connection becomes invalid, for example because the access was revoked, a warning will be shown the next time the connection is used.  
You can then open the connection settings and connect your account again.  

When [exporting macros](Exporting-and-importing-individual-macros), the client secret and the authorization of your account are not included.  
Whoever imports them has to connect their own account.  

## Troubleshooting

Solutions marked with "Own credentials:" only apply if you [use your own Google Cloud project](#using-your-own-google-cloud-project).  

| Message | Solution |
|---|---|
| Client ID and client secret are required! | Own credentials: Enter both values from step 7 of [Creating the OAuth credentials](#creating-the-oauth-credentials). |
| Access was denied! | You clicked "Cancel" in the browser.<br>Own credentials: The publishing status of your project might still be "Testing" and your Google account is not added as test user. Publish your app as described in step 5 of [Creating the OAuth credentials](#creating-the-oauth-credentials). |
| Client ID or client secret is invalid! | Own credentials: Check that both were copied completely and belong to the same OAuth client. |
| The authorization expired or was revoked! | Connect your account again.<br>Own credentials: If this happens every 7 days, publish your app as described in step 5 of [Creating the OAuth credentials](#creating-the-oauth-credentials). |
| The "YouTube Data API v3" is not enabled for your Google Cloud project! | Own credentials: Enable the API as described in step 3 of [Creating the OAuth credentials](#creating-the-oauth-credentials). It can take a few minutes until the change is active. |
| The connected Google account does not have a YouTube channel! | Create a YouTube channel first, or select the channel of your brand account when signing in. |
| Timed out waiting for approval in the browser! | Click "Connect Account" again and complete the steps in your browser within 120 seconds. |
| Failed to reach the Google servers! | Check your internet connection and firewall. |
| Failed to start the local server receiving the authorization! | A firewall or security software might block OBS from receiving the authorization from your browser. |
| Failed to connect the account! (...) | The text in brackets is the reason reported by Google. More details can be found in the OBS log. |

Own credentials: If your browser shows an error mentioning `redirect_uri_mismatch`, the OAuth client was not created with the application type "Desktop app".  
Create a new OAuth client as described in step 6 of [Creating the OAuth credentials](#creating-the-oauth-credentials).  

If actions or conditions do not work as expected, the reason reported by YouTube is written to the OBS log, for example `liveStreamingNotEnabled` if your channel is not enabled for live streaming yet.  
