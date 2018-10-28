Runing VirtualBox GUI together with VBoxVmService
------------------

### Before VirtualBox 4.2.0 ###

Before VirtualBox 4.2.0, it's possible to run VirtualBox GUI and VBoxVmService at the same time. Both the GUI and VBoxVmService will create an interface to VirtualBox DCOM server, resulting two running VBoxSVC.exe processes. Those two VBoxSVC.exe processes don't see each other which do bring two side effects:

* The status of the VMs started by VBoxVmService can not be shared with VirtualBox GUI. 
* If you change VM settings on GUI, and the VM is running in VBoxVmService, the change might get discarded. 

### Issue on VirtualBox 4.2.0 and later ###

Since 4.2.0, something has changed in the way VirtualBox DCOM server is initialized. We don't know exactly what it is yet but it's no longer possible to create the second VBoxSVC.exe process. The result is you can't run VirtualBox GUI any more when VBoxVmService is running. If you need to change setting for a VM, you'll have to stop VBoxVmService manually, then start VirtualBox GUI and make whatever change you need, then close GUI and start VBoxVmService again.


### The work around ###
User mnz2000 on VirtualBox forum found out a way to get around this limit by changing DCOM properties. Here is how:

1. Open Command Prompt (select Run from the Start menu, and enter "cmd").
2. Enter DCOMCNFG and press Enter. Component Services MMC app opens.
3. Expand Component Services -> Computers -> My Computer -> DCOM Config -> VirtualBox Application.
4. Right-click VirtualBox Application and select Properties.
5. Switch to the Identity tab and select "This user". Enter your credentials (the ones you use to log on to the server).

You'll also need to modify VBoxVmService service to run as the same user at Computer Management Console. This solution comes with another benefit that the VM stats are shared between GUI and VirtualBox service.

However, this solution is not perfect either. When DCOM server is set to run as "This user", the VMs started by VirtualBox GUI has no window -- everything on GUI are now redirected to a hidden window owned by the DCOM server process. If you need to see the window, you can stop VBoxVmService manually, change DCOM properties back to "The Launching user". 

### After VirtualBox 5.0.0 ###

It's possible to run VirtualBox GUI and VBoxVmService at the same time again. There is the same limitation like pre 4.2.0 versions that status of the VMs started by VBoxVmService can not be shared with VirtualBox GUI.