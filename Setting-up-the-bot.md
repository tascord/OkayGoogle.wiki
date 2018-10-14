## This is a simple guide to get OkayGoogle up and running on a Windows system.

### Step 1 - Install Node.JS:
Head over to [The NodeJS Website](https://nodejs.org/en/) and download the current LTS version.
Download and run the installer, then follow instructions to install node.

### Step 2 - Download the bot:
Hop on over to [The Bots GitHub Release Page](https://github.com/tascord/OkayGoogle/releases) and find the release tagged "Latest Release". Then download "Source Code (zip)". Once downloaded, unzip the file and navigate to the folder that was created, then the folder in that folder of the same name.

### Step 3 - Installing Dependencies:
Hold Control + Shift and Right Click, then click either "Open command window here" or "Open PowerShell window here", either works. Run "npm i". Wait for the installation to finish. You can tell when the instillation is completed when the window prompts you for an OwnerID.

### Step 4 - Creating A Bot Account:
Go to the [Discord Developer Portal](https://discordapp.com/developers/applications/). Click the "Create An Application" button. Put the bots name in the "Name" text box and Add an avatar by clicking the "MA" text thingo. After your done naming and icon-ing your bot, click the "Bot" button under settings on the left. Click "Add Bot" agree to the confirmation that pops up. Keep this window open, we'll need it in a sec.

### Step 5 - Youtube API Keys: 
Yeet over to [The Google API Console](https://console.developers.google.com). Click the "Create A Project" dropdown, then "New Project". Name your project accordingly to the bot then continue. Now click the "Enable API's And Services" button. Search for "Youtube Data" and click on "YouTube Data API v3". Click "Enable" and wait a sec for it to be added. Once its been added, you should see a "Create Credentials" button, click it. Fill in the following data:
* Which API are you using? | YouTube Data API v3
* Where will you be calling the API from? | Other non-Ui
* What data will you be accessing? | Public Data
Then click "What Credentials Do I Need". Keep this window open as well.

### Step 6 - Filling In Data And Running The Bot:
Okay, time to enter in all the data you need for the bot. Open the console asking for an OwnerID. Open up discord and go to Settings > Appearance. Scroll down and enable "Developer Mode". Then, send a message (anywhere, it doesn't matter) and right click on your name. Click "Copy ID", go back to the console and right click. It should've entered a string of numbers. If it isn't prompting you for another question hit enter. For the bot prefix, enter in a prefix you want. The prefix is what you type before a command, so that the bot interprets it as a command. For example if you put in "!" if you wanted to run the help command you'd write "!help". This **CANNOT** have a space in it. Once entered, hit enter and go back to the "Discord Developer Portal" which you should still have open. Click "Copy" under the token header. Go back to the console and right click, once again, if it doesn't automatically ask the next question, hit enter. For the YouTube API Key, go back to the Google dev console, copy the API Key and enter it in to the console. You should now be asked if you want to use the admin dashboard, if you do skip to the next step now, otherwise hit enter and your done. Simply run "node okaygoogle.js" and the bot will start running.

### Admin Dashboard - Optional
To get the admin dashboard running, simply fill in the following data to the prompt after following the above steps.


### FFmpeg (Music Bot)
To use the music function of the bot, install FFmpeg.

FFmpeg Install Tutorials
* [WikiHow](https://www.wikihow.com/Install-FFmpeg-on-Windows)  
Note: if you don't have FFmpeg installed, the bot will crash if you try and run a music command.