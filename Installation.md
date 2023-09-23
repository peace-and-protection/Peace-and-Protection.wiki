## First steps

* Obtain a legal copy of mIRC. Get it [here](http://www.mirc.com/get.html). Half-price voucher [here](http://www.mirc.com/register.php?coupon=MIRC-SWV0-MNKL).
* Obtain a copy of Peace and Protection script. Download either [the latest tag](https://github.com/peace-and-protection/Peace-and-Protection/tags) or [master/dev version](https://github.com/peace-and-protection/Peace-and-Protection/archive/master.zip)

## Second steps

1. Install mIRC;
2. Run mIRC (please note that %appdata%\mIRC is created);
3. Turn off 'Confirm when using a command that may run a script' in mIRC Options. (Alt + O > Category: Other > Confirm... button > bottom check box)

  ![ScriptWarning](http://i.imgur.com/rjPtOIV.png)

4. Unzip and place the **addons**, **script** and **themes** directories as well as the files **kicks.txt**, **quits.txt**, **whatsnew.txt**, **pp-faq.txt** and **pp-readme.txt** in %appdata%\mIRC
5. In the status window in mIRC, type `/load -rs script\first.mrc` and press [Enter]
6. Enjoy!

  ![PnPStartup](http://i.imgur.com/nS66Sln.gif)

## Error messages?

`* No such identifier: $_cfgi (line 825, first.mrc`

You probably have `Identifier Warning` enabled under mIRC's script editor > menubar > Options. Make sure this is disabled.