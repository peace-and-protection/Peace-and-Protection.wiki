### Template
```
; #= placeyouridhere -rs
; ########################################
; Peace and Protection
; PnP <Addon name> (standard addon)
; ########################################

#.ppa.info off
[addon]
name=
group=
popup=
author=
version=
url=
email=
id=placeyouridhere
ppver=4.22
config=
help=
unload=
vars=
vars2=
windows=
dialogs=
timers=
sockets=
hashcid=
hashpnp=
[files]
1=
[other]
1=
[notes]
1=
[menu]
1=
[nicklist]
1=
[query]
1=
[channel]
1=
[interfaces]
bot=
#.ppa.info end

on *:LOAD:{
  ; PnP check
  if (!$_ispnp) {
    echo 4 -ati2 *** This addon requires Peace and Protection by pai to use.
    echo 4 -ati2 *** You can download Peace and Protection at http://www.kristshell.net/pnp/
    .timer -mio 1 0 .unload -rs " $+ $script $+ "
    halt
  }
  ; Invalid load method check
  if (!$istok($_cfgx(addons,ids),$readini($script,n,addon,id),32)) {
    .timer -mio 1 0 .unload -rs " $+ $script $+ "
    dispa Unloading ' $+ $script $+ ' $chr(40) $+ addon is not properly loaded; use /addon to load it $+ $chr(41)
    halt
  }
}
```
### Explanation

As you can see Pai wraps the meta and configuration data pertaining to the file in group **#.ppa.info** (/help Groups). Within this group she creates an INI file layout with [section] and key=item pairs. This allows her to easily reference the information within.


| [Addon] | Explanation |
| --- | --- |
| name= | Friendly name of the addon.
| group= | group=Core for addons that are included within PnP. 
| popup= | Name of the popup that is displayed under menubar > PnP > Addons 
| author= | The creator of the addon.
| version= | The version of the addon.
| url= | The webpage / home of the addon or author.
| email= | Send support emails here.
| id= | The internal ID of the addon.
| ppver=4.22 | Set this to 4.22. If set below 4, then upon loading the addon, file addon320.mrc is loaded as well. See [Addon.mrc - L73](https://github.com/solbu/Peace-and-Protection/blob/master/script/addon.mrc#L73)
| config= | Specify alias for configuration.
| help= | Specify alias for help.
| unload= | This alias is run when the addon is uninstalled.
| vars= | The unset command is run against these specified vars when the addon is uninstalled. See /help /unset
| vars2= | The `set command is run against these specified vars when the addon is uninstalled. Space delimited.
| windows= | These windows are closed when the addon is uninstalled. Space delimited.
| dialogs= | These dialogs are closed when the addon is uninstalled. Space delimited.
| timers= | These timers are turned off when the addon is uninstalled. Space delimited. 
| sockets= | These sockets are closed when the addon is uninstalled. Space delimited.
| hashcid= | These cid specific hashes are deleted (wildcard ok). Space delimited.
| hashpnp= | These hash items under hash table **pnp** are deleted (wildcard ok). Space delimited.

| [Files] | Explanation |
| --- | --- |
| 1=  | Start with 1= and increment as necessary. First item is always the actual .ppa file. When clicking on Delete in the addon dialog, all files under [Files] and [Other] are deleted.

| [Other] | Explanation |
| --- | --- |
| 1=  | See above.

| [Notes] | Explanation |
| --- | --- |
| 1=  | Start with 1= and for every new paragraph increment it. Put your information about the addon here. Gets displayed in the addon dialog.

| [Menu] | Explanation |
| --- | --- |
| 1=  | This builds a popup menu under PnP > Addons > **Addon name** 

| [Nicklist] | Explanation |
| --- | --- |
| 1=  | This builds a popup menu when you right-click a nick.

| [Query] | Explanation |
| --- | --- |
| 1=  | This builds a popup menu when you right-click in a query.

| [Channel] | Explanation |
| --- | --- |
| 1=  | This builds a popup menu wen you right-click in a channel.

| [Interfaces] | Explanation |
| --- | --- |
| bot=  | Bot interface. Gets used in opcmd.mrc.



