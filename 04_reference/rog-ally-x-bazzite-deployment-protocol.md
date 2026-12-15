<!-- Deposited from Google Drive root 2026-12-15. Original title: ROG Ally X: Bazzite Deployment Protocol | modified 2026-04-26 | stratum: current Signal -->

ROG Ally X: Bazzite Deployment Protocol
Phase 1: Image Flashing
Insert the SanDisk 128GB Micro SD card into the Selore USB-C dock.
Connect the dock to the Katana PC.
Download the Bazzite (Deck/Handheld architecture) image file.
Launch BalenaEtcher, select the Bazzite image, target the Micro SD card, and initiate the flash.

Phase 2: Hardware & BIOS Handoff
Disconnect the dock from the PC and connect it to the ROG Ally X. Ensure a physical keyboard is plugged into the dock for navigation.
Power on the Ally X while holding the Volume Down button to enter the BIOS.
Navigate to Advanced Mode > Security.
Disable Secure Boot. (Critical step: Linux will refuse to boot if Microsoft's Secure Boot remains armed).

Phase 3: The Installation Wipe
Access the Boot Menu (typically F8 from the BIOS) and select the dock/USB interface as the primary boot device.
Follow the on-screen Bazzite installer prompts.
Select the option to completely erase the internal disk. This nukes Windows and the problematic MediaTek driver suite entirely.
