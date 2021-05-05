

# General Troubleshoot

### Bug report    

:warning: **You should first search the issue on the `issue tab`, whether the same bug had already been reported or not**      
**Its time savier for me and you. If you are not satisfied with the answer given there, Just post/ask on the same report thread      
whatever its in closed or open state.**       


## Any Installation related problems    

Its mostly like Your system is not updated with the official repo, or not synced with mirrors for days.       
This type of issue already had been reported. see [here](https://github.com/pipewire-debian/pipewire-debian/issues/4).        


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


## Troubleshooting any broken links      

**If any weblinks/References through out this wiki has been broken, then search that weblinks/References          
 on [wayback machine](https://archive.org/)**        





# Other Troubleshooting Page
 
- [PipeWire Upstream](https://gitlab.freedesktop.org/pipewire/pipewire/-/wikis/Troubleshooting)  
- [blueman-Upstream](https://github.com/blueman-project/blueman/wiki/Troubleshooting)
- [Arch-Linux](https://wiki.archlinux.org/title/PipeWire#Troubleshooting)    
- [Arch-blueman](https://wiki.archlinux.org/title/Blueman#Troubleshooting)
- [Gentoo](https://wiki.gentoo.org/wiki/PipeWire#Fixes_and_workarounds)    


