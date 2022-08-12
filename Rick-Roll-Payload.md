# Rick Roll Payload

## payload.vbs

```
Option Explicit

dim oPlayer
dim x
set x = WScript.CreateObject("wscript.shell")
set oPlayer = WScript.CreateObject("WMPlayer.OCX")

x.Run(x.Path + "\volup.vbs", "hidden")

while true
oPlayer.URL = "http://tinyurl.com/s63ve48"
oPlayer.controls.play
while oPlayer.playState <> 1 ' 1 = Stopped
WScript.Sleep 100
wend
oPlayer.close
wend
```

## volup.vbs

```
Option Explicit

dim x
set x = CreateObject("WScript.Shell")

do
x.SendKeys(chr(&hAF))
loop
```