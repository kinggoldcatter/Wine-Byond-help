# Common issues
## Byond is stuck on the loading screen / error code 256
Please make sure you installed the correct byond 64bit byond needs the x64 installer (the x86 is borked on wow64 wine [I should really make an issue when I have the time])<br />
<img width="436" height="358" alt="image" src="https://github.com/user-attachments/assets/828b6515-8dea-4061-a345-dd3c38ed2714" /><br />
if you are using a 32bit prefix you need the x86 install as 32bit prefixes can not run 64 bit programs even when working correctly.


## I dont have audio on arch
install `pipewire-alsa` or some equivalent make sure your audio driver is set to alsa and that should make it work

## Lutris/Wine is not closing/opening after one launch
webview2 brings with it the Microsoft Edge Updater which (randomly) starts itself and has a very peculiar senese of when it wants to close which blocks lutris/wine from closing and therefore opening again<br />
<br />
You have two simple solutions which both boil down to killing the Edge Updater <br />
<img width="1170" height="450" alt="image" src="https://github.com/user-attachments/assets/c2557a67-72f8-4832-8910-03366ce6b7fa" /><br />
1. open the wine task manager (you can do this in lutris by pressing on the wine glass and pressing wine taskmanager) then go to processes and then end `MicrosoftEdgeUpdate.exe*32` <br />
2. using your normal system task manager kill lutris/wine (depening on how you launch it) and then relaunch <br />


<br /><br />
after doing either of these you will be able to launch byond again without issue
<br /><br />
TODO: there is a script and some other ways to deal with this look into it and add them as the "hard way"

## Horrible flickering on the panels!
this seems to be caused by a bug in the wine window manager that causes wine to not understand how window decorations work.<br />

There is two solutions.<br />

1. Use proton-ge-12 or newer (maybe not 13 it seems a bit buggy) as I was searching for a complex window manager patch solution gabe and his arch angel glorious eggroll backported the fix to the webview2 installer!<br />
- ~~it just works! Im not sure if its proton's custom vkd3d or what but it works!~~ it might work in some cases give it a try!
2. the issue is only present if the wine window manager is allowed to mess up eaither force your window manager to use decorations on wine (gnome seems to hate this) or get a window manager who wants too I suggest kwin as it allows you to run it inside of your normal window manager.
- just install kwin and then add the command prefix `kwin_wayland --xwayland` (warning this is mostly just theoretical as I was unable to recreate the bug with any of the window managers I installed so you should just use ge tbh)
- kwin also sometimes refuses to apply window decoration controls sometimes (steam deck kwin specifically it seems?) 


## Mangohud does not work!
Byond is 32 bit you need the 32 bit mango hud to have it work<br />
if you have it installed make sure dxvk is enabled some older installers disable it for byond

## Bad FPS on Nividia cards
enabling dxvk has helped alot with fixing fps issues on team green cards but others have reported it breaking Byond completely so try it and see which one are you!<br />
this has also been noted to sometimes cause flickering in tguis

## Panels are Laggy / Typing is Slow (WebView 2 GPU Acceleration)
So, while using Wine, WebView2 fails to detect the GPU, so it ends up turning GPU acceleration off and draws every panel, such as chat, popups, etc, via software, and on a single thread. This makes clicking in panels laggy, and even typing! So, you can force it to work with a few Chromium Flags.  Do note, this seems to have worked for me, but it requires further testing from others. So, use at your own risk! 

**The flags have to go in the HKLM registry key.** Wine runs every process at a "high integrity level", and for those WebView2 ignores both the `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` environment variable and anything under HKCU, so neither works. Only HKLM is read.<br />

Run this against your BYOND Prefix:
```
WINEPREFIX=~/Games/byond wine reg add 'HKLM\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments' /v '*' /t REG_SZ /d '--ignore-gpu-blocklist --use-gl=angle --use-angle=d3d11 --disable-direct-composition' /f
```

Afterward, restart your BYOND! Otherwise it won't detect correctly, or work for that matter!

To check that it's working, with BYOND Open:
```
ps -eo args | grep -- '--type=gpu-process' | grep -oE -- '--use-(gl|angle)=[a-z0-9]+'
```
* `--use-angle=d3d11` means GPU acceleration is on.
* `--use-gl=disabled` means it's still software.

As a headsup, --ignore-gpu-blocklist on it's own does nothing. 
* Tested with BYOND 516.1685 (32-bit client), wine-11.16-staging (Kron4ek), AMD RX 9070 XT on Mesa, **DXVK off** (it goes through Wine's own d3d11). Untested with DXVK on and on Nvidia. Please report!
* GPU mode uses more RAM per webview process (~770 MB each here). If BYOND runs in a memory-capped scope (e.g. `systemd-run -p MemoryHigh=...`). There's a workaround, that I'll also list below.
* On wine 11.15 the GPU path showed the white/black offset bar. 11.16 and 11.17 didn't have it. 11.17 has an issue though where it struggles to keep window focus. (This is not a GPU Acceleration Issue).

IN THE CASE THAT IT DOES NOT WORK:
**Undo:** `WINEPREFIX=~/Games/byond wine reg delete 'HKLM\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments' /f`<br />
<br />

## BYOND is using a ton of RAM with GPU Acceleration on (Limiting WebView2 Processes)
So, WebView2 gives every page and embededded site it's own renderer process. Chat, Popups, Music, Embeds, etc. With GPU Acceleration on, each renderer can coast about 770MB, even though the pages are only a few MB ov Javascripts. On 10 renderes, this can ammount to 7.7 GB just for panels. 

You can cap how many renderer processes WebView2 spawns so the pages share them.<br />
<br />
**This replaces the GPU flags, it doesn't add to them.** The registry value is one single command, so include both sets of flags in the same command:
```bash
WINEPREFIX=~/Games/byond wine reg add 'HKLM\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments' /v '*' /t REG_SZ /d '--ignore-gpu-blocklist --use-gl=angle --use-angle=d3d11 --disable-direct-composition --renderer-process-limit=2 --process-per-site --disable-site-isolation-trials' /f
```
Afterward, fully close BYOND and start it again. The flags only take effect at launch.<br />
<br />
**To check that it's working**, join a game, open some panels, then:
```bash
pgrep -fc 'msedgewebview2.*--type=renderer'
```
You should see around 2–3 instead of ~10.<br />
<br />
My results on Sigrogana Legend 2, at about the same session length:
* Before: 10 renderers, **~9.9 GB** total for BYOND
* After: 2 renderers, **~4.1 GB** total for BYOND

**Undo** (keeps GPU acceleration, just drops the limit):
```bash
WINEPREFIX=~/Games/byond wine reg add 'HKLM\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments' /v '*' /t REG_SZ /d '--ignore-gpu-blocklist --use-gl=angle --use-angle=d3d11 --disable-direct-composition' /f
```

Notes:
* Trade-off: pages now share processes, so one heavy page can make the others stutter, and sites embedded in the panels (YouTube etc.) are less isolated from each other. If panels feel worse, try `--renderer-process-limit=4` as a middle ground.
* If BYOND runs in a memory-capped scope (e.g. `systemd-run -p MemoryHigh=...` in the Lutris command prefix), hitting the cap makes the kernel throttle it, which feels like lag. Either raise the cap or use this limit.
* This is separate from the slow memory leak in the "Byond is using a ton of memory!" section below. It cuts the fixed per-process cost, doesn't resolve the leak! If anything, it's a patch!
* Tested with BYOND 516.1685 (32-bit client), wine-11.16-staging, AMD/Mesa, DXVK off.


## Nothing is rendering!!
not sure the cause of this but the easiest try disabling esync and fsync; exiting full-screen also seems to help sometimes. <br />
If those did not fix it or if you want a more stable solution [ntsync](https://docs.kernel.org/next/userspace-api/ntsync.html) has been found to a fix it as well. <br />
If your kernel is newer then 6.15 it is as simple as `# modprobe ntsync` and having a ntsync patched wine (the Lutris script has this by default.) this will only enable it until you restart your computer but all distros have solutions for permanent module loading <br />
<br />
Here is some instructions for working with modules:<br />
[Arch](https://wiki.archlinux.org/title/Kernel_module)<br />
[Fedora](https://docs.fedoraproject.org/en-US/fedora/f40/system-administrators-guide/kernel-module-driver-configuration/Working_with_Kernel_Modules/)<br />
[Mint](https://forums.linuxmint.com/viewtopic.php?t=449946)<br />
(Note: if you use a kenel newer then 6.15 you only need to use modprobe and the ntsync.conf; The udev rules are not needed)<br />
TODO: add more for more distros

## Byond is using a ton of memory!
### Update: wines newer then 10.17 ish have mostly sloved this if you use the newest wine it should mostly be fine

Webview 2 under Wine suffers from some sort of bug that causes it to max out on ram usage no matter what. This is exacerbated by wow64 where the previous 32-bit webview would take 4.5 gb the new 64-bit now takes around 9.5 (tested on tgmc)
Ill post a bug report on wine but for now we only have work arounds. <br />
There is two "solutions." <br />
1. (Recommended) Just add more swap. A swap file uses your hard-drive as ram as webview is being buggy this wont even slow you down as most of the bloated ram wont even be used. If you have 16 Gibs, 20 Gibs of swap is suggested and plenty (increase the swap as needed or as you want more browser tabs open while you are playing)
- Here are some guides for setting up/increasing swap.<br />
[Arch](https://wiki.archlinux.org/title/Swap)<br />
[Fedora](https://discuss.techlore.tech/t/how-to-increase-swap-size-in-fedora-linux/5802/2)<br />
[Mint](https://forums.linuxmint.com/viewtopic.php?t=284301)<br />
<br />

2. if you do not care about spaceman dm breaking or using deprecated features using a 32-bit prefix will cut that 9.5 gib ram footprint in half! This may still not be enough but it is a nice savings.<br />
scroll up to 'Installing a 32-bit prefix with Lutris' and follow that.<br />

TODO: add manuel install instructions for 32-bit<br />
TODO: make winehq bug report<br />

## I Cant reach the Client/Server/Reconnect menu!
The button is windows only, for (some) TG and bay forks you can just press F1 on your keyboard to open it (Works in full screen as well!) 
<br /> 
For CM you should be able to use .options (may work for other forks? just try it)

## I run byond on a tiling WM (niri/hyperland/sway/ect) but all that appears is a small white window with a blue icon!!!
This is kinda a bug with wine where the byond pager dose not open by default luckily that small window 
<br />(pictured here)<br />
<img width="265" height="132" alt="image" src="https://github.com/user-attachments/assets/b666e741-eb86-494d-bdd1-9e7e5b20821e" />
<br />is actually a bar icon for opening the pager just click the small blue icon and the pager will open allowing you to play your games

## I run byond on Hyprland, and keep having white flashes when resizing windows
This bug is caused by incorrect resizing sync support for xwayland. There is a third party [fork of hyprland](https://github.com/Greencus/Hyprland_NET_WM_SYNC_REQUEST/tree/feature/xwayland-sync-request) that implements the sync fix. Don't expect this to get patched into upstream hyprland, vaxry has expressed that he does not wish to maintain the feature in a previous bug report. This is not managed by the repo owners, please make sure you trust anything you run.

## I run byond on a traditional WM (Plasma/Gnome/Cosmic/ect) and all that appears is an Icon on the task bar/BYOND fades out and doesn't open a new window after loading screen!!!
It is kinda a bug with wine where the BYOND pager dose not open by default. Luckily, that small icon lets you open the pager by just pressing it, so just press it and you can play!
<img width="581" height="135" alt="image" src="https://github.com/user-attachments/assets/688a4e07-c7c7-4a1f-9380-fc5ee4ac50ec" />

## BYOND crashes immediately with an Unhandled page fault/non-zero exit code
This was reported on Debian and the x64 installer script
The installer completes, but launching `byond` crashes without opening a window. The log can contain:

```
wine: Unhandled page fault on read access to 000000FB at address 7BD5FE8D
0160:fixme:dbghelp:i386_stack_walk new PC=2290c8 different from Eip=7bd286c7
Monitored process exited.
Initial process has exited (return code: 1280)
```

First, disable GameMode/Feral GameMode for BYOND, since it does not currently play well in GameMode scopes.

<img width="800" alt="Lutris Wine configuration screenshot 1" src="https://github.com/user-attachments/assets/9777c4d4-fd31-4c49-bbd2-0d997973594c" />
<img width="800" alt="Lutris Wine configuration screenshot 2" src="https://github.com/user-attachments/assets/29bc4c59-001e-4549-93b8-d1540a60b37d" />

Confirm that both of these paths exist in the prefix:

```
<prefix>/drive_c/Program Files (x86)/BYOND/bin/byond.exe
<prefix>/drive_c/Program Files (x86)/Microsoft/EdgeWebView/Application
```

If it still crashes, close down lutris comepletely and check Lutris debug output (``lutris -d``) and run the installer again, look for warnings related to wineserver such as:


```
warning: Unknown file arch of /usr/bin/wineserver.
warning: Unknown file arch of /usr/bin/wine.
warning: WoW64 type could not be detected.
```
> [!NOTE]
> A non-zero installer exit such as 50944 followed by `regsvr32: Failed to load DLL '...\BYOND\bin\byondstub.dll'` is normal behavior for the BYOND installer.

These warnings suggest Lutris may have selected a Wine package or runner without usable WoW64 support. Debian packages some Wine components separately, and in the reported case the system-provided Wine64 package was not detected correctly. Pointing Lutris at the 64-bit Wine executable alone did not fix the problem.

The confirmed working fix was to install and select a Wine build with WoW64 support in Lutris, such as the vanilla builds from [Kron4ek/Wine-Builds](https://github.com/Kron4ek/Wine-Builds/releases), rather than relying on the problematic Debian/Lutris Wine package. 

Lutris's manually installed runners can be placed under `~/.local/share/lutris/runners/wine/` (or `~/.var/app/net.lutris.Lutris/data/lutris/runners/wine/` for Flatpak Lutris), then selected before reinstalling with the x64 script. 
> [!NOTE]
> The same fix can also be attempted through a gui wine manager like [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/).

<img width="800" alt="Selecting a manually installed Wine runner in Lutris" src="https://github.com/user-attachments/assets/10f385ec-e04f-476f-b5f6-633b8c8783d2" />
<img width="800" alt="Lutris runner selection for the Wine build" src="https://github.com/user-attachments/assets/fb8d4cde-ab35-431f-9003-13c463c6cbd0" />

> [!NOTE]
> you can ignore 10.8 wine if newer versions work better for you.

After changing the Wine runner, fully close Lutris and rerun the x64 installer. The issue was resolved for the reporter after installing and selecting a Wine build with WoW64 support.

## The Script just fails when installing byond/VCrun!!! 
we do not have a real good solution for this if we are honsest but most of the time it appears this is usally an issue with your proton/wine version or your winetricks version. so try swapping between proton and wine versions I try to keep the note at the top of this file up to date with a version of proton ge that works. winetricks is a bit more tricky try updating it first in your package manager and then enable system wine tricks in lutris <br />
<img width="848" height="640" alt="Pasted image (5)" src="https://github.com/user-attachments/assets/982ec9c7-ad22-4335-b7d1-c172b106fe70" />
<br /> then make sure you have the latest wine tricks ***USUALLY*** your package manager of choice will have it but please look on their [github](https://github.com/Winetricks/winetricks) to make sure if the one your system provides does not work, manully place the winetricks from thier git in your bin folder.

## There are extra black unclosable windows on Goon / Other!!
this is a bug in wine (https://bugs.winehq.org/show_bug.cgi?id=59932) fixed in verison 11.13. It was apprently not present in wine 9.0 but due to the lack of webview2 fixes in older versions I suggest just trying to change to a version with the nessary 11.13 fix.

## Invisible text in some in-game panels (especially in Sigrogana Legend 2)
Wine does not at the moment does not implement all RichEdit functions from windows. luckliy we can just tell wine to install the actual msftedit dll itself!
if you want to add it to an old prefix use this command 
```
WINEPREFIX=/path/to/prefix winetricks riched20 msftedit
```
otherwise newer scripts from this repo do it automatically for new prefixes!

## If you dont see your issue here please open a issue on this repo 
I and others really dont mind helping people getting this setup

# Visual studio code development issues

## Everything compiles but it closes immediatly when launching without an error.
Extension cant find wine prefix
* follow steps 1 - 4 from [Setting up launch json](README.md#launchjson-and-correct-wine-prefix) to add correct prefix.
* to verify the path atleast exist, try 
    ```bash
    ls "<insert path in quotes here>"
    ```

##  Could not find the task 'dm: build - name.dme'
Extension cant find byond directory.
* follow steps 2 - 6 in [extensions and settings](README.md#setting-up-visual-studio-code-develeopment) to set correct byond path.
* to verify the path atleast exist, try 
    ```bash
    ls "<insert path in quotes here>"
    ```

## execvp(3) failed.: No such file or directory
binfmt.d cant find the correct wine path.
* Make sure /etc/binfmt.d/wine.conf follows the correct format **:DOSWIN:M::MZ::/your/path/bin/wine:** - mind the colon at the end.
* use absolute pathing only. ~/..../bin/wine -> **/var/home/username**/..../bin/wine
* see if wine is installed differently with:
    ```bash
    which wine
    ```
* If installing wine from lutris, then use the correct path to it. Usually there are a few options in **~/.local/lutris/runners/wine/**. pick the one used to setup byond. Remember to **remove ~ and replace with absolute homefolder path**
