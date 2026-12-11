# NAS Setup
 
# Creating the VM
 
**Path:** `VirtualBox > Machine > New`
 
- **VM Name:** `AGNB_NAS1`
- **ISO Image:** the Windows Server 2025 evaluation ISO
  - VirtualBox detects the edition as `Windows Server 2025 Standard Evaluation`.
- **OS Version:** `Windows Server 2022 (64-bit)`
  - This is the closest version VirtualBox lists, and it only sets default VM settings.
- **Proceed with Unattended Installation:** unticked
  - I ran the Windows installer myself.
 
<img src="/Images/NAS1_Setup1.png" width="600" alt="New Virtual Machine window for AGNB_NAS1">
 
---
 
# Joining the Domain
 
**Path:** `System Properties > Change... > Member of > Domain`
 
Before joining, the server's DNS has to point at the DC (`10.0.2.10`), since that is how it finds `AGNB.lab`.
 
- **Computer name:** `AGNB_NAS1`
- **Member of:** `Domain`
- **Domain:** `AGNB.lab`
- Windows asks for the name and password of an account with permission to join computers to the domain.
- The server restarts to finish joining.
 
<img src="/Images/NAS1_Setup2.png" width="600" alt="Computer Name/Domain Changes window joining AGNB.lab">
 
---
 
# Moving the Server to the Servers OU
 
A newly joined computer lands in the default **Computers** container. That is a container, not an OU, so GPOs cannot be linked to it. A dedicated OU for servers allows server-only policies later.
 
**Path:** `Active Directory Users and Computers > right-click AGNB.lab > New > Organizational Unit`
 
- **Name:** `Servers`
- **Protect container from accidental deletion:** ticked
  - Stops the OU from being deleted by mistake.
 
<img src="/Images/NAS1_Setup3.png" width="600" alt="New Object - Organizational Unit window creating the Servers OU">
 
Then moved **AGNB_NAS1** from **Computers** into **Servers** (right-click the computer, **Move**).
 
<img src="/Images/NAS1_Setup4.png" width="600" alt="Servers OU containing the AGNB_NAS1 computer account">
 
---
 
# Installing the File Server Roles
 
**Path:** `Server Manager > Add Roles and Features > Server Roles > File and Storage Services`
 
Expanding **File and Storage Services** shows that **Storage Services** is already installed. The file server pieces are under **File and iSCSI Services**.
 
<img src="/Images/NASSetup1.png" width="600" alt="Select server roles page showing File and Storage Services">
 
## Roles Selected
 
- **File Server:** required. This is the role that allows SMB file shares.
- **DFS Namespaces:** gives users one friendly path (like `\\AGNB.lab\Shares`) that can point to shares on any server, so a share can move later without changing anyone's drive mappings.
- **DFS Replication:** keeps folders in sync between two or more servers. It does nothing with a single file server, so it is only here for later.
 
<img src="/Images/NASSetup2.png" width="600" alt="File Server, DFS Namespaces, and DFS Replication selected">
 
- **File Server Resource Manager:** adds folder quotas, file screening (blocking file types), and storage reports.
- Clicked **Add Features** on the popup to install the management tools, then **Next** through Features and **Install**.
 
<img src="/Images/NAS1_Setup3.png" width="600" alt="File Server Resource Manager also selected">
 
The installation succeeded on `AGNB_NAS1.AGNB.lab`, with the DFS Management Tools and File Server Resource Manager Tools added. No reboot was needed.
 
<img src="/Images/NAS1_Setup4.png" width="600" alt="Installation progress showing the roles installed successfully">
 
---
 
# Adding a Data Disk
 
The shares live on their own disk so the OS drive (C:) stays clean.
 
## Creating the Virtual Disk in VirtualBox
 
**Path:** `VM Settings > Storage > Controller: SATA > Add Hard Disk > Create`
 
The VM has to be powered off first.
 
- **Type:** `VDI (VirtualBox Disk Image)`
- **Allocation:** dynamically allocated
  - **Pre-allocate Full Size** is left unticked, so the file only grows as data is written.
 
<img src="/Images/NASSetup4.png" width="600" alt="Create Virtual Hard Disk dialog">
 
- **Name:** `AGNB_NAS1_data.vdi`
  - Renamed so it is easy to tell apart from the OS disk, `AGNB_NAS1.vdi`.
- **Size:** `30 GB`
  - Plenty for a lab.
 
<img src="/Images/NASSetup5.png" width="600" alt="Virtual disk named AGNB_NAS1_data at 30 GB">
 
Once chosen, the new disk shows under the SATA controller next to the OS disk and the Windows ISO.
 
<img src="/Images/NASSetup6.png" width="600" alt="AGNB_NAS1 storage settings with the data disk attached">
 
## Initializing the Disk
 
**Path:** `Server Manager > File and Storage Services > Volumes > Disks`
 
Disk 1 shows as 30 GB with the partition **Unknown**, meaning it has not been initialized.
 
- Initializing asks for confirmation because it erases the disk. That is safe here, since the disk is new and empty.
- The disk is initialized as **GPT**.
 
<img src="/Images/NASSetup7.png" width="600" alt="Initialize Disk warning in Server Manager">
 
## Creating the Volume
 
Right-click **Disk 1** and select **New Volume...**
 
<img src="/Images/NASSetup8.png" width="600" alt="Disk 1 right-click menu with New Volume">
 
If the disk has not been initialized yet, the wizard offers to bring it online and initialize it as GPT.
 
<img src="/Images/NASSetup9.png" width="600" alt="Offline or Uninitialized Disk prompt">
 
- **Volume size:** `30 GB`
  - Uses the full disk.
 
<img src="/Images/NASSetup10.png" width="600" alt="Volume size set to 30 GB">
 
- **Drive letter:** `E`
  - The wizard chose `E` because `D` is already used by the virtual DVD drive.
 
<img src="/Images/NASSetup11.png" width="600" alt="Drive letter E selected">
 
- **File system:** `NTFS`
  - The file system that stores the file and folder permissions used to control who can access what.
- **Allocation unit size:** `Default`
- **Volume label:** `Data`
- **Generate short file names:** unticked
  - Only needed for very old 16-bit applications.
 
<img src="/Images/NASSetup12.png" width="600" alt="File system NTFS with the volume label Data">
 
The wizard finished with every step completed.
 
<img src="/Images/NASSetup13.png" width="600" alt="New Volume Wizard completed successfully">
 
The same setup from PowerShell:
 
```powershell
Get-Disk | Where-Object PartitionStyle -eq 'RAW' | Initialize-Disk -PartitionStyle GPT -PassThru | New-Partition -AssignDriveLetter -UseMaximumSize | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Data"
```
 
## Checking the Drive Letter
 
**Path:** `Disk Management > right-click the volume > Change Drive Letter and Paths`
 
The `Data` volume has the drive letter `E:` assigned.
 
<img src="/Images/NAS1_Setup7.png" width="600" alt="Change Drive Letter and Paths showing E assigned to Data">
 
## The Share Folder
 
Created a folder named `Share` at the root of `E:`. Every share folder goes inside it, such as `E:\Share\Users` and `E:\Share\IT`.
 
<img src="/Images/NAS1_Setup8.png" width="600" alt="Data (E:) in File Explorer containing the Share folder">
 
---
 
# Creating the Users$ Share
 
This share holds every user's home folder. The parent folder is `E:\Share\Users`.
 
**Path:** `Folder Properties > Sharing > Advanced Sharing`
 
- **Share this folder:** ticked
- **Share name:** `Users$`
  - The trailing `$` makes it a hidden share, so it does not show up when browsing the network.
 
<img src="/Images/NASSetup14.png" width="600" alt="Advanced Sharing window with the share name Users$">
 
## Share Permissions
 
- **Everyone:** `Full Control`
- The share permissions are left open on purpose. NTFS permissions on the folder do the real access control.
- The most restrictive of the share and NTFS permissions always wins.
 
<img src="/Images/NASSetup15.png" width="600" alt="Share permissions with Everyone set to Full Control">
 
After clicking OK, the Sharing tab shows the folder as **Shared** with the network path `\\AGNB_NAS1\Users$`.
 
<img src="/Images/NASSetup16.png" width="600" alt="Sharing tab showing the network path \\AGNB_NAS1\Users$">
 
## Share Settings
 
**Path:** `Server Manager > File and Storage Services > Shares > Users$ > Properties > Settings`
 
- **Enable access-based enumeration:** ticked
  - Users only see the folders they have permission to open.
- **Allow caching of share:** unticked
  - Stops offline copies of home folders, which can cause sync conflicts and stale files.
- **Encrypt data access:** unticked
  - Not needed for this lab.
 
<img src="/Images/NASSetup17.png" width="600" alt="Users$ share settings with access-based enumeration enabled">
 
 
# NTFS Permissions on Users
 
**Path:** `Folder Properties > Security > Advanced`
 
## Disable Inheritance
 
- Clicked **Disable inheritance**.
- Chose **Convert inherited permissions into explicit permissions on this object**.
  - This keeps the existing entries so I can remove just the ones I don't want. The other option removes everything, including my own admin access.
 
<img src="/Images/NASSetup18.png" width="600" alt="Block Inheritance prompt">
 
## Remove the Broad Entries
 
- Removed the two `Users` group entries.
- Kept **Administrators**, **SYSTEM**, and **CREATOR OWNER**.
  - CREATOR OWNER gives whoever creates a folder full control of it, so each user owns their own home folder.
 
<img src="/Images/NASSetup19.png" width="600" alt="Advanced Security Settings after removing the Users entries">
 
## Add Domain Users
 
- **Principal:** `Domain Users`
  - **Locations** has to be set to `AGNB.lab` and **Groups** ticked under Object Types, since the local server cannot see domain groups.
- **Applies to:** `This folder only`
- **Traverse folder / execute file**
- **List folder / read data**
- **Create folders / append data**
- Nothing else is ticked, so users can create their own folder here but cannot open anyone else's.
- The yellow `Unable to contact Active Directory to access or verify claim types` warning only affects the optional conditions feature and can be ignored.
 
<img src="/Images/NASSetup20.png" width="600" alt="Permission entry set to This folder only with three permissions ticked">
 
---
 
# Creating the IT Department Share
 
A shared folder for the IT department, locked down with a security group. The folder is `E:\Share\IT` and the share is `\\AGNB_NAS1\IT`.
 
## Security Group
 
**Path:** `Active Directory Users and Computers > Groups OU > New > Group`
 
- **Group name:** `GG_IT`
- **Group scope:** `Global`
- **Group type:** `Security`
- The IT users are added as members. Permissions are given to the group instead of to individual users, so adding or removing someone is just a group membership change.
 
## Share Permissions
 
**Path:** `Folder Properties > Sharing > Advanced Sharing > Permissions`
 
- **Share name:** `IT`
- **GG_IT:** `Full Control`
- **Administrators:** `Full Control`
  - Kept so I cannot lock myself out of the share.
- **Everyone:** removed
  - While `Everyone` is in the list, the other entries do nothing, because it already lets anyone connect.
- Each entry's checkboxes are set separately, so each one has to be selected and checked.
 
<img src="/Images/NASSetup21.png" width="600" alt="Share permissions with Administrators and GG_IT">
 
## Share Settings
 
**Path:** `Server Manager > File and Storage Services > Shares > IT > Properties > Settings`
 
- **Enable access-based enumeration:** ticked
- **Allow caching of share:** unticked
  - Clients always work directly on the server, with no offline copies and no sync conflicts.
- **Enable BranchCache on the file share:** greyed out
  - It needs caching turned on and the BranchCache role service, neither of which I use.
- **Encrypt data access:** unticked
 
<img src="/Images/NASSetup22.png" width="600" alt="IT share settings with access-based enumeration enabled and caching off">
 
The `IT` share now shows in the Shares list next to `Users$`, at `E:\Share\IT`.
 
<img src="/Images/NASSetup23.png" width="600" alt="Shares list showing IT and Users$">
 
## NTFS Permissions
 
**Path:** `Folder Properties > Security > Advanced`
 
- Disabled inheritance and converted the inherited permissions into explicit permissions.
- Removed the broad `Users` entries.
- Added **GG_IT** with `Modify`, applied to `This folder, subfolders and files`.
  - **Locations** has to be set to `AGNB.lab` to find the group.
- Kept **Administrators**, **SYSTEM**, and **CREATOR OWNER**.
- With share and NTFS permissions together, the most restrictive one wins. `GG_IT` members get Modify, and everyone else is denied by NTFS.
 
The drive for this share is mapped with Group Policy. See [GP Drive Mapping](https://github.com/SethIT280/Active-Directory-Home-Lab/blob/main/Doc/GP%20Folder/GP%20Drive%20Mapping.md).
