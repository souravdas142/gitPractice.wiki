

# General Troubleshoot

## If there is no sound comming from your headset/speaker

**Step 1 :** first check your PipeWire server is working 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `pactl info | grep "^Server"`

**Step 2 :-** 

&nbsp;&nbsp;&nbsp;&nbsp;  **a)** Then check whether there is any error or warning on running PW services.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  `systemctl --user status pipewire{,-pulse}.{socket,service} pipewire-media-session.service`

&nbsp;&nbsp;&nbsp;&nbsp;  **b)** If there is any error or warning, restart whole pipwire Services.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  `systemctl --user restart pipewire{,-pulse}.{socket,service} pipewire-media-session.service`

&nbsp;&nbsp;&nbsp;&nbsp;  **c)** If solved stop here.

**Step 3 :-** 

&nbsp;&nbsp;&nbsp;&nbsp; **a)** If not solved, check whether there is any error or warning on `bluetooth.service`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  `systemctl status bluetooth.service`

&nbsp;&nbsp;&nbsp;&nbsp;  **b)** If there is any error on `bluetooth.service` restart it.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  `systemctl restart bluetooth.service`

&nbsp;&nbsp;&nbsp;&nbsp;  **c)** If solved stop here.  
&nbsp;&nbsp;&nbsp;&nbsp;  **d)** Otherwise go to **step 2**


# Other Troubleshooting Page

[Upstream](https://gitlab.freedesktop.org/pipewire/pipewire/-/wikis/Troubleshooting)  
[Arch-Linux](https://wiki.archlinux.org/title/PipeWire#Troubleshooting)    
[Gentoo](https://wiki.gentoo.org/wiki/PipeWire#Fixes_and_workarounds)    


