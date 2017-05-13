# File
SCRIPT\SNOTICE.DAT

# Usage of file
Stores overview of server notices (SNOTICES)

# Usage in PnP
Loads snotices in PnP > Options > Display > Server notices.
```
  ; Display - Server notices
  :10
  loadbuf -otsnotice $dname 223 "script\dlgtext.dat"
  if ($hget(pnp.config,snotice.on)) did -c $dname 213
  did -c $dname 223 $calc(1 + $findtok(-si2 @SNotice,$hget(pnp.config,snotice.win),32))
  var %ln = 1,%filter = $hget(pnp.config,snotice.f)
  while ($read(script\snotice.dat,n,%ln)) {
    var %data = $ifmatch,%to = 218
    if ($mid(%filter,%ln,1)) %to = 216
    did -a $dname %to %data
    did -i $dname $calc(%to + 1) $didwm($dname,%to,%data,1) %ln
    inc %ln
  }
  return
```
