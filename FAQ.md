# FAQ
### What are the prerequisites for the player?

✔ A Windows Desktop PC  
✔ [.NET Framework 4.6.1](https://dotnet.microsoft.com/download/dotnet-framework/net461) installed  
✔ osu! installed with an osu!.db file (Beatmaps imported in osu!)  
✔ An internet connection for the first start, to get language files etc.  

### Why does the player not start?

- Is everything installed?
- After trying to start, were any logs generated in the logs folder?  
  If so, please report them to Founntain via [issues](https://github.com/Founntain/osuplayer-issues/issues/new/choose) or the [Discord](https://discord.com/invite/RJQSc5B)

### Why does my import not work?

Check if your osu!.db file is valid, as we had cases, where the player couldn't read the osu!.db properly
If you think your osu!.db is not valid, by checking if the imported songs are displayed correctly and not like *??? - ALiCE'S EMOTiON - LUNA*  
If this is the case, make sure the player is closed and delete your osu!.db file (you can also make a backup), start osu! and go into the song selection in solo mode.  
Now osu! should process all beatmaps again. When osu! is done, close osu! and start the import in the osu!player again.

### Why is my profile not loaded?

Check if there is a `user.json` in the `%appdata%/founntain/osu!player plus` folder. If there is `user.json` please open and check if there is data inside. Like your ID. If this is the case the profile should be loaded, however if you still think your profile is not loaded you can manually load it.

Right click the logo on the top left and select Load Profile from ID. A window should open. Enter your ID in there and hit enter, when everything went good you should get a message that a profile with your name hopefully got loaded.  
![](https://x.founntain.de/RhpPvZWR.png)

If you dont have your ID, please contact Founntain. Via [discord](https://discord.com/invite/RJQSc5B), Discord DM *(Founntain#7777)* or via mail osuplayer@founntain.de. So we can resolve the issue with your profile together.

**Never and with never we mean never post your ID to everyone, because people could load your profile with the ID**
