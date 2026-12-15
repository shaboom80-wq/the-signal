<!-- Deposited from Google Drive root 2026-12-15. Original title: EXCALIBUR_BAZZITE_PREP_CRIB_NOTES_V2 | modified 2026-05-31 | stratum: current Signal -->

EXCALIBUR: BAZZITE DUAL-BOOT PREP (CRIB NOTES)
Follow these concise steps to clear Windows layout locks and shrink the C: partition to its absolute minimum footprint for the Bazzite dual-boot deployment.
PHASE 1: KERNEL LOCKOUTS (EVICT SQUATTERS)
Stop the Windows kernel from writing to unmovable files before touching any partition tools.
1. Nuke Hibernation
Open Command Prompt or Terminal as Administrator.
Run the following command to instantly delete hiberfil.sys and free up ~16 GB:
powercfg /h off
2. Kill the Pagefile (Virtual Memory)
Press Win + R, typesysdm.cpl, and press Enter.
Navigate to: Advanced tab -> Performance (Settings) -> Advanced tab -> Virtual Memory (Change).
Uncheck "Automatically manage paging file size for all drives".
Select C:, check No paging file, and click Set.
Click OK to confirm.
3. Disable System Protection (Clear Event 259 Blocks)
Still insidesysdm.cpl, switch to the System Protection tab.
Select the C: drive and click Configure.
Select Disable system protection.
Click Delete to wipe all existing volume shadow copies/restore points, clearing layout blocks.
4. Flush System Memory
Reboot Excalibur to completely drop these files off the NVMe sector map.
PHASE 2: SURGICAL DEFRAG & SECTOR CONSOLIDATION
Pack the remaining data tightly into the starting sectors of the drive.
Open Command Prompt as Administrator.
Run the consolidation defrag to force free space to the end of the volume:
defrag C: /X /V
PHASE 3: PARALLEL SHRINK EXECUTION (DISKPART)
Bypass standard GUI limitations to extract the raw, unallocated space.
Open Command Prompt as Administrator and launch diskpart:
diskpart
Target Disk 0 and the Windows volume by executing:
select disk 0select volume Cshrink querymax
SANITY CHECK: Review the output ofshrink querymax(in MB). Do not attempt to shrink by an amount larger than this value.
Execute the final carve-out:
shrink desired=XXXXXX
(Replace XXXXXX with your target allocation value in MB to leave a clean unallocated pool for Bazzite).
