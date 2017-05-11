# File
SCRIPT\DLGTEXT.DAT

# Usage of file
Stores text used in PnP dialogs.

# Usage in PnP
Loads text in PnP dialog controls. For example:

[`loadbuf -otconfig $dname 901 "script\dlgtext.dat"`](https://github.com/solbu/Peace-and-Protection/blob/master/script/config.mrc#L564)

The -o switch indicates that you have specified [dialog id] parameters instead of a window name in order to load text into a custom dialog control.

The -t switch loads the text under the [topic] section in an INI or plain text file.
