# Let's make a weather add-on - Part 3

Impatient and want to get the `/weather` command returning data? Have a play with this:

```
;/weather London,uk
;/weather New York,us
;/weather -m Amsterdam,nl
;/weather -i Los Angeles,us
;/weather -k Tokyo,jp
alias weather {
  if ($isid) return

  var %switch,%rest
  if (-* iswm $1) {
    %switch = $mid($1,2)
    %rest = $2-
  }
  else {
    %switch = m
    %rest = $1-
  }
  if (%rest) {
    if (%switch === m) {
      var %units $+($hget(pnp.config,weather.ustring),$hget(pnp.config,weather.mstring))
      %switch = metric
    }
    elseif (%switch === i) { 
      var %units $+($hget(pnp.config,weather.ustring),$hget(pnp.config,weather.istring))
      %switch = imperial
    }
    elseif (%switch === k) { 
      var %units $+($hget(pnp.config,weather.ustring),$hget(pnp.config,weather.kstring))
      %switch = kelvin
    }
    if (!$hget(pnp.config,weather.apikey)) { dispa Weather: API key not set! | halt }

    var %city $gettok(%rest,1,44)
    %city = $replace(%city,$chr(32),$chr(37) $+ 20)
    var %cc $gettok(%rest,2,44)
    var %pattern /^[%20a-z]{2,}$/i

    if (($regex(%city,%pattern)) && ($regex(%cc,/^[a-z]{2}$/i))) {
      var %jsonname $+(%city,.,%cc,.,%switch)
      if (!$JSON(%jsonname)) {
        var %page $+($hget(pnp.config,weather.apiurl),$hget(pnp.config,weather.pchar))
        %page = $+(%page,$hget(pnp.config,weather.qstring),%city,$chr(44),%cc)
        %page = $+(%page,%units))
        %page = $+(%page,$hget(pnp.config,weather.astring),$hget(pnp.config,weather.apikey))    
        JSONOPEN -u %jsonname %page
        if ($json(%jsonname).httpStatus == 200) {
          dispa Weather: $regsubex($json(%jsonname).string,/(\d)/g,$:t(\1)))
        }
        elseif ($json(%jsonname).string) dispa Weather: $v1
        else dispa Weather: Can't contact server, are you connected to the internet?
      }
      else {
        var %dt $json(%jsonname,dt).value
        if ((!%dt) || ($calc($ctime - %dt) >= 600)) { 
          JSONCLOSE %jsonname 
          .timer -mio 1 0 weather $unsafe($1-)
        }
        else dispa Weather (cached): $regsubex($json(%jsonname).string,/(\d)/g,$:t(\1)))
      }
    }
    else dispa Usage: /weather [-m|i|k] {city},{country code}
  }
  else _dialog -am weather weather 
}
```
We'll modify it later. Obviously it needs JSON For mIRC. I've scripted this alias for you to get it, but it's not perfect enough yet. It will need some more work:

```
alias getJFM {

  ; sha-512 of JSON For mIRC.mrc v1.0.4000
  var %sha512 b29de8c964b002d089fa030a9a5357e3c737f17cd16309c0fa82142120a590db2223d4703cafe97f37b65de170bb4d9dbf7bb508f4052a47a2127fc74c10a6d6

  ; check if JSON For mIRC is loaded
  if ($isalias(JSONVersion)) {
    var %file $isalias(JSONVersion).fname
    if ($sha512(%file,2) != %sha512) .unload -rs $qt(%file) | return $getJFM
    else return 0
  }
  elseif ($1 isnum) {
    if ($urlget($1).state == fail) { dispa Downloading failed. Are you connected to the internet? | halt }
    elseif ($zip($urlget($1).target,eo,scripts)) { 
      var %dir $+(scripts\,JSON-For-Mirc-1.0.4000)
      var %file $qt($findfile(%dir,JSON For mIRC.mrc,1))
      if (($sha512(%file,2) == %sha512) && ($input(Would you like to load $nopath(%file) $+ ?,yq))) .load -rs %file
      .remove $urlget($1).target
    }
    else { dispa Something went wrong unzipping $:t($urlget($1).target) }
  }
  else { 
    var %url https://github.com/SReject/JSON-For-Mirc/archive/v1.0.4000.zip
    var %target JFM.zip
    return $urlget(%url,gf,%target,getJFM)
  }
}
```
