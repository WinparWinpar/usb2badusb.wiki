## payload.vbs

```
Option Explicit

Dim oPlayer
Dim x
Set oPlayer = WScript.CreateObject("WMPlayer.OCX")
Set x = WScript.CreateObject("WScript.Shell")

x.Run(x.Path + "\volup.vbs", "hidden")

While true
oPlayer.URL = "https://tinyurl.com/s63ve48"
oPlayer.controls.play()
While oPlayer.playState <> 1 ' 1 = Stopped
WScript.Sleep(100)
Wend
oPlayer.close
Wend
```

## volup.vbs

```
Option Explicit

Dim x
Set x = WScript.CreateObject("WScript.Shell")

Do
x.SendKeys(chr(&hAF))
Loop
```