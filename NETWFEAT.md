# File
SCRIPT\NETWFEAT.DAT

# Usage of file
Stores information regarding services on networks.

# Usage in PnP
```
tokenize 32 $read(script\netwfeat.dat,tns,$hget(pnp. $+ $cid,net))
  hadd pnp. $+ $cid -serv $1
  hadd pnp. $+ $cid -servopt $2
  hadd pnp. $+ $cid -servaddr $replace($3-,???,$gettok($server,-2-,46))
 
  ; Chops all servnicks pre-@; replaces ??? in addresses
  var %servnick = $3-
  var %num = $numtok(%servnick,32)
  while (%num >= 1) {
    %servnick = $puttok(%servnick,$gettok($gettok(%servnick,%num,32),1,64),%num,32)
    dec %num
  }
  hadd pnp. $+ $cid -servnick %servnick
```
