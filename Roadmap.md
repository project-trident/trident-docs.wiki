Loose roadmap for Trident development work, broken down by task.

**2.0 Release**
 - New network manager (gui)
 - New service manager (gui)
 - New package manager (gui)
 - New update manager (gui)
 - New firewall manager (gui)

**1.0 Release** [Target: End of Jan 2020]
 - Lumina update with Void-Linux system integrations enabled
 - lumina-calculator package
 - lumina-pdf package
 - trident-core package (server/system setup)
   - Need trident-update script (generate zfs snapshot, then perform package updates)
 - trident-desktop package (desktop system setup and packages)

**BETA release** [DONE]
 - Get ZFS boot environments working
 - Get ZFS home-directory encryption working
 - Get bootloader integrations finished (zfsbootmenu - EFI only)
 - Get the netinstaller finished up
 - Start getting the package sets defined between Void, Server, and Desktop "flavors"

**ALPHA release** [DONE]
 - Quick and dirty install of Void Linux on ZFS
 - New ISO generation process for netinstalls
 - Work out distribution systems