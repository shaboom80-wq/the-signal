<!-- Deposited from Google Drive root 2026-12-15. Original title: MSI Katana Dual-Boot Manifest: Pop!_OS & Windows V2 | modified 2026-05-25 | stratum: current Signal -->

MSI Katana Dual-Boot Manifest: Pop!_OS & Windows
A comprehensive protocol for configuring a dual-boot environment on the MSI Katana, isolating Windows, and deploying Pop!_OS with a shared NTFS bridge.

Phase 1: Carve Out the Void (Windows Disk Management)
Boot into Windows.
Press Win + X and open Disk Management.
Right-click the C: drive in the visual layout and select Shrink Volume.
Calculate the total combined space needed for both the Pop!_OS installation and the internal shared partition (1 GB = 1024 MB). Enter this total combined number into the "amount of space to shrink in MB" box.
Click Shrink to create one massive block of unallocated space.

Phase 2: The Safe Mode Trap (Command Prompt)
Force Windows into Safe Mode on the next boot to protect it from the upcoming motherboard lobotomy.
Press Win + R, type cmd, and press Ctrl + Shift + Enter to run as Administrator.
Execute:bcdedit /set {default} safeboot minimal

Phase 3: BIOS & VMD Assassination (MSI Hidden Menu)
Reboot the system and mash the Delete key to enter the MSI BIOS.
Press the MSI cheat code (Right Shift + Right Ctrl + Left Alt + F2) to unlock the advanced BIOS menu.
Navigate to the hidden settings and disable Secure Boot.
Go to System Agent (SA) Configuration -> VMD Setup Menu and disable the Intel VMD storage controller. Save and reboot.

Phase 4: Windows Storage Repair (Command Prompt)
Let Windows boot into Safe Mode so it fixes its own storage drivers automatically.
Once booted, open Command Prompt as Administrator again.
Execute:bcdedit /deletevalue {default} safebootto disable Safe Mode, then shut down.

Phase 5: Partition Strategy & Live Environment
Boot into the Pop!_OS live USB by mashing F11 during startup to access the MSI Boot Menu. Select the USB drive. Select the default boot option and allow the system to unpack to RAM. [*1]
Once on the desktop, select Custom (Advanced) installation to preserve the existing Windows installation.

Phase 6: Carving the Drive (GParted)
Open Modify Partitions to launch GParted. Isolate the designated ~200GB block of unallocated space and create three distinct partitions, leaving the remaining ~112GB completely untouched. [*2]

Phase 7: Partition Assignment & Installation
Return to the main Pop!_OS installer screen and actively assign the newly created blocks. Do not touch the remaining unused space or the Windows NTFS partitions. [*3]
Assign the 1024 MB partition as Boot (/boot/efi).
Assign the 16384 MB partition as Swap.
Assign the 85000 MB partition as Root (/). Ensure "Format" is toggled on.
Execute the installation by clicking "Erase and Install" and complete the user account creation.

Phase 8: Establishing the NTFS Bridge
To enable seamless file sharing between Windows and Pop!_OS, format the remaining dead space into a shared drive.
Boot into Pop!_OS and launch the Disks utility.
Select the ~112 GB Free Space block on the primary Kingston NVMe drive.
Create a new partition using the maximum available size.
Set the volume name to BRIDGE and the type to For use with Windows (NTFS). [*4]

Phase 9: BIOS Hierarchy Optimization
Configure the MSI motherboard to prioritize the Linux bootloader over the Windows Boot Manager, preventing Windows from hijacking the boot sequence.
Mash the Delete key during startup to enter the MSI BIOS.
Navigate to the Boot tab. [*5]
Set Boot Option #1 to [Hard Disk:Pop!_OS 24.04 LTS].
Press F10 to save and exit.

Troubleshooting Appendix
[*1] System Halt on MSI Emblem: If the initial USB boot appears to freeze on the MSI logo, it is unpacking the live environment to RAM. Allow up to 5 minutes. If hard-frozen, restart and edit the boot parameters to include nomodeset.
[*2] GParted Keyboard Input Failure: The Linux Live USB frequently disables the Numpad. To input partition sizes:
a) Use the top row number keys exclusively.
b) If all keyboard input is rejected, manually drag the graphical slider at the top of the "Create new Partition" window to the left until the target MB is approximated.
[*3] Installer Rejection / Greyed Out "Erase and Install": The installer requires a Root (/) assignment to proceed. If the button is inactive, ensure the ext4 partition has both "Use partition" and "Format" toggled on, and "Use as" explicitly set to Root (/).
[*4] NTFS Bridge Read-Only Lock (Linux Side): Windows "Fast Startup" locks NTFS drives via hibernation, preventing Linux from writing to the Bridge.
Resolution: Boot into Windows, open a Command Prompt as Administrator (Ctrl+Shift+Enter), and execute:
powercfg -h off

If Linux still denies right-click folder creation after rebooting, force ownership via the Pop!_OS terminal:
sudo chown -R $USER:$USER /media/$USER/BRIDGE

[*5] Pop!_OS Missing from Primary BIOS Boot List: MSI BIOS groups hard drive bootloaders into a hidden sub-folder.
Resolution: On the Boot tab, select UEFI Hard Disk Drive BBS Priorities. Change Boot Option #1 in this sub-menu from Windows Boot Manager to Pop!_OS. Back out to the main Boot screen, and Pop!_OS will now be selectable as the master Boot Option #1.
