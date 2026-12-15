<!-- Deposited from Google Drive root 2026-12-15. Original title: Upate hangs bazzite | modified 2026-07-24 | stratum: current Signal -->

flatpak update

# Refresh appstream data
flatpak update --appstream

# Repair the Flatpak installation
flatpak repair

# Force a full update with more verbosity
flatpak update -y --verbose


flatpak list --app

# Check if brew is functional
brew --version

# Update and upgrade separately
brew update
brew upgrade


Bypass multi-updater

# System image only (if needed)
rpm-ostree upgrade

# Flatpaks only
flatpak update

# Homebrew only
brew update && brew upgrade

Additional cleanup steps

# Clean Flatpak unused runtimes and data
flatpak uninstall --unused

# Clear Flatpak cache (safe)
rm -rf ~/.cache/flatpak




General Guidance (Desktop and Handheld)
ujust update is a convenience wrapper that updates the system image, Flatpaks, and containers. When it hangs, the most common causes are a stuck rpm-ostreed transaction, incomplete downloads, corrupted metadata, or conflicts from layered packages.
Recommended first action on any Bazzite install:
Open a terminal (Desktop Mode is preferred on handhelds).
Run:Bash
ujust update
Allow it to finish completely, then reboot. System image updates only apply after reboot.
Troubleshooting Steps When It Hangs
Execute these in order. They apply to both desktop and Deck images.
1. Inspect the current state
Bash
rpm-ostree status
Note any pending or incomplete deployments.
2. Restart the update service
Bash
sudo systemctl stop rpm-ostreed
sudo systemctl restart rpm-ostreed
3. Clean partial downloads and stale metadata
Bash
sudo rpm-ostree cleanup -m
or the broader cleanup:
Bash
ujust clean-system
4. Cancel any active transaction and force a manual upgrade
Bash
sudo rpm-ostree cancel
sudo rpm-ostree upgrade
(You may also try rpm-ostree update.)
5. Monitor the process in real time
Bash
journalctl -u rpm-ostreed -f
6. Reset layered packages (if conflicts persist)
This removes all packages layered on top of the base image:
Bash
rpm-ostree reset
After a successful update and reboot, re-layer any required packages.
7. Full reset sequence (last resort)
Bash
sudo rpm-ostree reload
sudo rpm-ostree cancel
sudo rpm-ostree cleanup -m
sudo rpm-ostree upgrade
Additional Notes
Ensure adequate free disk space (several gigabytes recommended; official guidance requires at least 3 %).
On desktop images, background updates can start automatically when the system is idle. A hang during an automatic update is handled with the same steps above.
On handheld images, initiating large updates from Game Mode is more prone to stalls; Desktop Mode (or a TTY) is more reliable.
Network conditions can make large image pulls appear frozen for extended periods, especially when pulling from CDNs.
If the issue continues after the cleanup and daemon restart steps, the output of rpm-ostree status along with any visible error messages will help narrow the cause further.

