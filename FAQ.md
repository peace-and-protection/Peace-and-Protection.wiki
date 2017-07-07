### Themes

#### A dark theme such as found in NoNameScript or nbs-irc?   
[Check the themes repository](https://github.com/solbu/Peace-and-Protection/tree/themes) and download all or one. Alternatively, check the MTS repository at [team clan x](http://www.team-clanx.org/mts/).
### (ZNC) Bouncer

#### Support for znc.in/server-time[-iso]? I.e.: When I connect to my (znc) bouncer the timestamps from the BNC server are overwritten by PnP in mIRC with the current time.

See: [http://forums.mirc.com/ubbthreads.php/topics/260894/Override_timestamp_with_/echo_#Post260894](http://forums.mirc.com/ubbthreads.php/topics/260894/Override_timestamp_with_/echo_#Post260894)

Also see: [https://www.github.com/acvxqs/PnPAddons422](https://www.github.com/acvxqs/PnPAddons422) - BNC.PPA (And experimental addon that appends the server-time timestamp to the end of text.

Don't know if we will ever push these changes to the PnP repository, but you can go through `last.mrc` and make the following changes:

Everywhere there is an echo command, delete the `-t` switch and add `$asctime($iif($msgstamp,$msgstamp,$ctime),$timestampfmt) `

For example on line 155 - last.mrc change this:

`set -u %:echo echo -lmbfti2 $chan`

to:

`set -u %:echo echo -lmbfi2 $chan $asctime($iif($msgstamp,$msgstamp,$ctime),$timestampfmt)`

Note: You will have to make these changes in the entire text theming group (#pp-texts) that runs from line 124 to line 761 in last.mrc.  
You will also have to make additional changes in some aliases such as in line 95 - `alias show.opnotice`.

Note to self: There's also the automatically generated `themeals.mrc` file...