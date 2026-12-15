<!-- Deposited from Google Drive root 2026-12-15. Original title: Glyn's Hot Fix | modified 2026-05-31 | stratum: current Signal -->

Glyn's Hot Fix
This document contains essential technical commands and configurations for dual-booting Windows and Bazzite, alongside system optimization steps.
1. Windows Shutdown Fix (Disable Fast Startup)
This command prevents Windows from hibernating the kernel, which is a common cause of shutdown hangs in dual-boot environments.
# Run in PowerShell (Admin)powercfg /h off
2. Fedora/Bazzite GRUB Configuration
If GRUB is not detecting your Windows partition, follow these steps to enable os-prober and configure the menu timeout.
# Edit the GRUB configuration filesudo nano /etc/default/grub# Add or update the following lines:GRUB_DISABLE_OS_PROBER=falseGRUB_TIMEOUT=10# Update the GRUB configuration to apply changessudo grub2-mkconfig -o /boot/grub2/grub.cfg
3. Time Synchronization (Clock Drift Fix)
Prevents time discrepancy between Linux and Windows by forcing Windows to use UTC.
# Run in Command Prompt (Admin)reg add "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
4. SSD Optimization (TRIM)
Ensures optimal SSD health and performance on the Linux side.
# Run in Terminalsudo systemctl enable --now fstrim.timer
5. Windows Telemetry Cleanup
Disabling these services helps reduce background resource usage and telemetry activity.
# Run in PowerShell (Admin)sc.exe stop DiagTracksc.exe config DiagTrack start= disabledsc.exe stop SysMainsc.exe config SysMain start= disabled
6. Bazzite Bloatware Purge & Opera Install
Removes Mozilla telemetry and mail bloat, and sets up Opera.
# Run in Terminal to nuke Firefox and Thunderbird Flatpaksflatpak uninstall -y org.mozilla.firefox org.mozilla.Thunderbird# Strip Firefox and Thunderbird from the base image (Requires reboot after)rpm-ostree override remove firefox firefox-langpacks thunderbird# Install Opera via Flatpakflatpak install -y flathub com.opera.Opera
