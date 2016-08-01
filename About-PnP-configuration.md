There are a couple of ways to edit PnP configuration.

#### Using the graphical interface

This is mostly self-explanatory. Simply browse through the PnP menu or right-click anywhere. 

P.S.: You can also double-click in the Status, Query and Channel windows as well as double-click on a nickname in the Nick List, Notify List and Message windows; according to these settings:

![dclick](http://i.imgur.com/pjyvtGi.png)

#### Using the command line interface

Most -if not all- options that you can set through PnP's dialogs, custom windows and menu's you can also set via a command.

##### Example 1

If you wish to automatically connect to EFnet network when mIRC starts and then auto-join the  #peace&protection channel, 
you can fill out the values and select the check-boxes via the graphical interface:

![settingfav](http://i.imgur.com/dqgHJGZ.png)

Or you can run a couple commands:

```
/fav + EFnet #peace&protection
/fav j EFnet on
/fav c EFnet on
```

##### Example 2

Adding Q bot (Quakenet) to the userlist with level 50 - Safe from protections:

![userlist](http://i.imgur.com/xPa7BLV.png)

Or via a command:

```
/user Q!TheQBot@Cservice.quakenet.org * 50
```

#### Using the filesystem

Caution to be advised! But sometimes this is the quickest and easiest option. For example when re-installing your entire configuration/profile:

* Quit mIRC if it's running
* Rename %appdata%\mIRC to %appdata%\mIRC.old
* Copy PnP installation files and folders to %appdata%\mIRC
* Start mIRC
* Run `/load -rs script\first.mrc`
* Quit mIRC
* Copy the CONFIG folder in %appdata%\mIRC.old to %appdata%\mIRC
* Start mIRC