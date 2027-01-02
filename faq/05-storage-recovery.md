# Storage & Recovery

## How do I import a VPN configuration file?

Go to Settings > Network > VPN, tap +, and select Import from file... to import an existing VPN configuration file.

<!-- keywords: import vpn, vpn file, vpn config file -->

## How do I change the USB mode on FuriOS?

Go to Settings > USB. Options include: MTP (file transfer), RNDIS (Ethernet over USB), and CD-ROM mode. You can also set the USB Power Role.

<!-- keywords: usb mode, mtp mode, file transfer -->

## What is RNDIS mode on FuriOS?

RNDIS creates an Ethernet network over USB between your phone and computer. Enable it at Settings > USB. This allows SSH access and network sharing via USB cable.

<!-- keywords: rndis, ethernet over usb, usb tethering -->

## What is USB CD-ROM mode on FuriOS?

CD-ROM mode makes your phone appear as a virtual CD-ROM drive to the computer. Enable at Settings > USB and select a CD-ROM image file.

<!-- keywords: cd-rom mode, usb cdrom, virtual cdrom -->

## How do I clear file history on FuriOS?

Go to Settings > Privacy & Security > File History & Trash. Toggle File History off to stop tracking, or tap Clear History to delete recent file history.

<!-- keywords: file history, recent files, privacy -->

## How do I check storage space on FuriOS?

Open the Usage app and go to the Storage tab to see total capacity, used space, and available space.

<!-- keywords: storage, disk space, free space -->

## How do I manage files on FuriOS?

Open Files (Nautilus), which is the default file manager. This is Linux underneath, so the terminal and the commands you already know work just as well.

<!-- keywords: file manager, files, folders, browse files -->

## How much storage does the phone have?

128GB UFS internal storage, plus a MicroSD slot that takes cards up to 1TB. The card goes in the second SIM slot.

<!-- keywords: storage, internal storage, how much storage, gb, microsd, sd card, expandable storage -->

## Why isn't my phone charging with my USB-C cable?

Some USB-C cables are data-only or carry limited power. The cable in the box is verified for charging. If the phone will not charge from a third-party cable, try the supplied one or another cable known to support USB-C Power Delivery.

<!-- keywords: not charging, usb cable charging, charging problem, cable not working -->

## Where can I find the flash guide?

View the flashing guide at https://furilabs.com/flash-guide/

<!-- keywords: flash guide, flashing, install os, firmware guide, flash link, flash page, flash url, flashing link, flashing page -->

## How do I boot my phone into recovery mode?

Recovery mode lets you perform low-level operations such as a factory reset, enabling SSH, or mounting your system to repair it from a shell. To enter recovery mode:

**Step 1 - Power off the device**

Shut down your phone completely. Hold the power button and select **Power Off**, or run:

`sudo poweroff`

Wait until the screen goes fully dark and the device is no longer vibrating or showing any indicator lights.

**Step 2 - Enter recovery mode**

With the device off, press and hold **Volume Up + Power** together. Hold both until the FuriLabs logo appears, then release. The phone boots into recovery instead of the normal FuriOS environment. On some devices you get a small boot menu first, from which you pick recovery.

**Step 3 - Navigate the recovery menu**

| Action | Button |
|---|---|
| Move up / down | Volume Up / Volume Down |
| Select / confirm | Power button |

The screen is also a touchscreen, so you can simply tap an entry.

The menu has: Reboot, Shutdown, Factory Reset, Toggle Theme, Terminal, Enable SSH and Mount rootfs, plus a brightness slider.

**Step 4 - Exit recovery**

When finished, select **Reboot** to return to FuriOS.

> Warning: **Factory Reset** erases everything on the phone and cannot be undone. Only proceed if you are certain, or if directed to do so by a FuriLabs engineer during a support session. If in doubt, raise a ticket at https://furilabs.com/tickets/ before proceeding.

<!-- keywords: recovery, reset, wipe -->

## How do I re-flash my phone?

To flash your phone, follow the directions at https://furilabs.com/flash-guide/ Flashing erases everything on the phone and cannot be undone. Only do it if you are certain, or if a FuriLabs engineer asked you to during a support session. If in doubt, raise a ticket at https://furilabs.com/tickets/ first.

<!-- keywords: flash, sp flash, reformat -->

## How do I get files off a phone that will not boot?

Boot into recovery and choose Enable SSH. Recovery asks for the username and password of an account that can administer the phone, typed on the phone's own screen, then brings up a USB network and shows IP Address: 192.168.2.15. Plug in a USB-C cable and from your computer run ssh yourname@192.168.2.15 with that same password. Choose Mount rootfs in the recovery menu to mount your system, then copy your files off with scp. Do this before any factory reset, because a reset erases everything.

<!-- keywords: recovery ssh, rescue files, broken phone backup, copy files off -->

## Does a factory reset erase my data?

Yes, completely, and there is no undo. Factory Reset writes a fresh userdata image and reflashes boot, dtbo and vendor. Copy anything you care about off the phone first, over SSH from recovery if the phone no longer boots.

<!-- keywords: factory reset, wipe, erase, data loss -->

## apt broke halfway through an upgrade, how do I fix it?

Open Console and run sudo apt --fix-broken install, then sudo dpkg --configure -a. Both may need to fetch packages, so the phone has to be online: use Wi-Fi, or plug the phone into your computer, set Settings > USB to RNDIS and share the computer's connection over that USB network. If the phone no longer boots far enough to open Console, enter recovery, choose Enable SSH, and from your computer run ssh yourname@192.168.2.15 and then furios-rootfs-shell apt --fix-broken install. That one command mounts your system, puts the clock right and runs what you give it inside your system rather than beside it, which is the difference between fixing the phone and fixing nothing. It needs your computer to share its connection first, see the next answer.

<!-- keywords: apt broken, dpkg interrupted, half configured, upgrade failed -->

## How do I give the phone internet while it is in recovery?

Recovery has no connection of its own, not even over Wi-Fi, so anything that
downloads packages has to borrow the connection of the computer you plugged the
phone into. With the phone in recovery and Enable SSH chosen, paste this into a
terminal on a Linux computer. It finds the two network interfaces by itself, so
there is nothing to fill in:

```
up=$(ip route show default | awk '{print $5; exit}')
usb=$(ip -o -4 addr show | awk -v up="$up" '/192\.168\.2\./ && $2 != up {print $2; exit}')
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -o "$up" -j MASQUERADE
sudo iptables -I FORWARD -i "$usb" -o "$up" -j ACCEPT
sudo iptables -I FORWARD -i "$up" -o "$usb" -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

The last two lines are there for computers where something has blocked traffic
from passing through, which some setups with Docker do, and they do no harm
where nothing has. Restarting the computer undoes all of
it. Sharing the connection from the desktop's own network settings instead does
not work here, because recovery hands out the addresses on that cable itself.

<!-- keywords: recovery internet, share connection, usb internet, no network in recovery, nat, apt in recovery -->

## My phone starts but I never get a login screen. What can I do?

If the system itself comes up but the screen stays dark or the login screen
never appears, the same menu you get in recovery can be opened on the running
system. Press and hold the assistant button, and keep holding it past the point
where a normal long press would have done something. The menu appears on top of
whatever is on the screen.

It also comes up by itself when the login screen has failed to start, so on a
phone that cannot draw a greeter at all you do not need to know the gesture.

From there you can open a terminal on your own system, enable SSH to reach the
phone from a computer, clear a failed login screen so it can start again, or
reboot. SSH and the terminal ask for the username and password of an account
that can administer the phone, typed on the phone's own screen, so the menu
hands nothing to somebody who has only picked the phone up.

Leaving the menu puts the phone back the way it was.

<!-- keywords: no login screen, black screen, greeter, rescue menu, assistant button, long press, stuck boot -->

## My phone says it started from the backup copy. What does that mean?

The phone keeps a copy of a system that is known to start in its unused boot
slot. If the phone's own boot image does not come up, the bootloader starts
that copy instead, and the notice is there to say so, because nothing else on
the screen would look any different.

Nothing has been lost. Your system, your files and your settings are where they
were, since only the boot image is involved.

Choose Repair and the working copy is put back where the phone starts from, and
the phone restarts into it. Choose Not now and the phone carries on from the
copy, and the notice comes back the next time it starts, so the repair is not
something you have to do at that moment.

<!-- keywords: backup copy, rescue slot, repair, started from backup, boot slot, fell back -->
