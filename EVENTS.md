# File
SCRIPT\EVENTS.MTP

# Usage of file
Stores 'events'.

# Usage in PnP
```
; Load missing events
    window -hnl @.thash
    loadbuf @.thash "script\events.mtp"
    var %line = 1,%max = $line(@.thash,0)
    while (%line <= %max) {
      var %data = $line(@.thash,%line)
      var %item = $gettok(%data,1,32)
      ; Add if missing
      if ($hget(%eventhash,%item) == $null) {
        ; Parse if not already a !Script
        if (& !Script * !iswm %data) hadd %eventhash %item $theme.precompile(%item,%prefix,%boldl,%boldr,%base,$gettok(%data,2-,32))
        ; else, remove !Script
        else hadd %eventhash %item $gettok(%data,3-,32)
      }
      inc %line
    }
    window -c @.thash
```