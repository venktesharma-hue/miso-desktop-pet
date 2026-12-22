<p align="center"><img src="Miso.png" width="160" alt="Miso, a golden fox with a green scarf"></p>

# Miso Desktop Pet

Miso is a small animated fox that walks over your Windows desktop. Give Miso a berry, play together, or let the fox nap beside your work.

## [Download Miso.exe for Windows](https://github.com/venktesharma-hue/miso-desktop-pet/releases/latest/download/Miso.exe)

Save the single file and double-click **Miso.exe**. Look near the bottom right of your screen. No installer, browser, or account is required. This is an unsigned Windows application, so you may see a publisher warning. The [release page](https://github.com/venktesharma-hue/miso-desktop-pet/releases/latest) includes a SHA-256 checksum.

| Action | How |
| --- | --- |
| Play | Click Miso |
| Move | Drag Miso |
| Feed | Right-click → Give a berry |
| Change behavior | Right-click → Wander, Follow cursor, Stay here or Sleep |
| Resize | Right-click → Size |
| Close | Right-click → Exit Miso |

Miso runs locally and does not add itself to Windows startup. To remove it, exit Miso and delete the file.

## Build from source

On Windows with the .NET Framework C# compiler, run this from the project root in PowerShell.

```powershell
& "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /nologo /target:winexe /optimize+ /platform:anycpu /win32icon:source\assets\miso.ico /out:Miso.exe source\Miso.cs
```

The drawing and animation code is in [Miso.cs](source/Miso.cs). The executable contains the icon and draws its own animation frames.
