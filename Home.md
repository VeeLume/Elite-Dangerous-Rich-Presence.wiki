# **Outdated Info, this needs a rewrite**

Welcome to the Elite-Dangerous-Rich-Presence wiki!

![](https://raw.githubusercontent.com/wiki/Lasa2/Elite-Dangerous-Rich-Presence/images/Rich-Presence.jpg)  
The config.ini is inside the main folder. Non Bold text is only for explanation.  
Following options are available:  

 **[path]**  
**journaldir: %USERPROFILE%/Saved Games/Frontier Developments/Elite Dangerous**  
The path to to journal folder. Should be working from the start.  
**[richpresence]**  
**cmdr: true**  
Shows the CMDR name on the large image.  
**power: true**  
Appends the pledged power to the CMDR name.  
**location: true**  
Shows the current System and Body/Station(if your near).  
**gamemode: true**  
Shows the current gamemode(solo(private/open).  
**multiplayertype: true**  
Shows if your alone, in a wing or in a multicrew session.  
**partysize: true**  
Shows the size of your mulicrew session. Sadly i cant track the size of the wing.  
**timeelapsed: true**  
Shows the elapsed time since you started the App.  
**ship: true**  
Displays a image of your current ship(or the gamelogo if your in a SRV).  
**shiptext: true**  
Appends the current shipname(e.g. ASP Explorer) to the CMDR name.  
**[rungame]**  
**path: C:/SteamLibrary/steamapps/common/Elite Dangerous/EDLaunch.exe**  
Insert you own path to the EDLaunch.exe or to steam to start ED with the args(It takes literally any exe). See this [issue](https://github.com/Lasa2/Elite-Dangerous-Rich-Presence/issues/6) to read more.  
Default Steam path: C:/Program Files (x86)/Steam/Steam.exe  
**args:**  
Defaults to nothing, if you set the path to steam insert -applaunch 359320 /EDH to launch ED:Horizon  
**run: true**  
Set to false if you want to disable the function.  
**wait: 10**  
Seconds the app waits after it launches the exe, if its too short if closes itself because no game or launcher is detected. Maybe you need to raise it when your PC is slow.