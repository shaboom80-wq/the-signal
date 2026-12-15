<!-- Deposited from Google Drive root 2026-12-15. Original title: Asus bazite actual | modified 2026-05-31 | stratum: current Signal -->

Bazzite Deployment Manifest: Asus Laptop
This document serves as the official technical manifest for the preparation and deployment of the Bazzite Linux operating system on an Asus host machine. It details the precise command-line execution for media creation, BIOS configuration, and Windows pre-flight checks required to successfully stage a dual-boot environment.

Phase 1: Bootable Media Creation
The installation media was created utilizing the dd utility via the bash terminal, targeting a physical USB flash drive. Strict path formatting was enforced to bypass syntax errors caused by spaces or parentheses in file nomenclature.
1. Drive Identification & Isolation
The target drive was identified using the lsblk command (assigned as /dev/sdc). To prevent the host OS from locking the drive during the burn process, all existing partitions were explicitly unmounted:
sudo umount /dev/sdc*
2. Image Execution
The unified Nvidia Bazzite ISO was written directly to the root hardware address of the flash drive. The bs=4M flag was utilized to optimize write speeds, alongside the status indicator.
sudo dd if=/var/home/smcdaniel/Downloads/bazzite-nvidia-open-stable-live-amd64.iso of=/dev/sdc bs=4M status=progress
3. Buffer Flush
Upon completion, the system cache was flushed to ensure all residual data was committed to the physical drive before hardware removal:
sync

Phase 2: UEFI/BIOS Configuration
To permit the execution of a third-party bootloader, the Asus host machine required specific UEFI parameter modifications.
BIOS Access: The UEFI interface was accessed by holding the F2 key during a cold boot sequence.
Security Protocol: Secure Boot was fully disabled to allow the Bazzite EFI to initialize without cryptographic rejection from the motherboard.

Phase 3: Windows Pre-Flight & Mitigation
Altering the Secure Boot state inherently modifies the Trusted Platform Module (TPM) environment, triggering Windows security tripwires.
1. PIN Lockout Resolution
As expected, Windows invalidated the user PIN upon detecting the TPM alteration. Access was restored by selecting the alternative sign-in options and authenticating via the primary Microsoft account password. The localized PIN was subsequently re-established within the Windows Account settings.
2. Hibernation / Fast Startup Audit
To prevent Windows from placing a hibernation lock on the internal NVMe drive (which prevents partition modification by the Linux installer), a Fast Startup audit was conducted via the legacy Control Panel (Hardware and Sound > Power Options > Choose what the power buttons do). The audit confirmed that root-level hibernation was already disabled on the host machine, rendering the Fast Startup feature inactive and clearing the drive for partitioning.
