<!-- Deposited from Google Drive root 2026-12-15. Original title: Project Rock: Nvidia Shield 2015 SSD Swap Manifest | modified 2026-05-26 | stratum: current Signal -->

Project Rock: Nvidia Shield 2015 SSD Swap Manifest
Objective
Complete surgical resurrection of the 2015 Nvidia Shield TV Pro by replacing the failed mechanical SSHD with a 500GB Samsung 870 EVO SSD and flashing a donor partition image. The device will be configured as a dedicated Plex media server and central file management node on the network.
Required Resources & Links
The Video Walkthrough: GingerGamingMentor's "Nvidia Shield TV Pro 2015 SSD Swap out + Regrease The APU!"Watch on YouTube
The Donor Brain (.img file): Clean 2015 Factory Image (500GB Partition Structure)Google Drive Download
The Flashing Software: HDD Raw Copy ToolDownload from HDDGURU
The Surgery Protocol
Get the Flashing Tool: Download HDD Raw Copy Tool to the Katana workstation. This exact software is required for sector-by-sector cloning of the Android partition structure. (Do not use Rufus or Etcher.)
Connect the SSD: Hook the new 500GB Samsung 870 EVO to the PC via a SATA-to-USB dock or connect it directly to an open SATA port on the motherboard.
Flash the Drive: Run HDD Raw Copy Tool as an Administrator. Select the extracted .img donor file as the Source. Select the new Samsung SSD as the Target.
Execute the Clone: Start the process. The tool must copy the entire 500GB capacity sector-by-sector, including unallocated space, which will take a couple of hours.
Reassemble the Shield: Once finished, carefully install the SSD into the Shield chassis. Connect the delicate SATA ribbon cable, secure the housing, and apply power.
Post-Op Network & Software Integration
Complete the initial Android TV setup.
Apply all available OS updates to bring the firmware current.
Install and configure Tailscale to link the Shield directly into the workstation ecosystem.
Connect the unit to the TIE Fighter wireless bridge for network access.
