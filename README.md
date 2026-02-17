This guide combines official Whonix KVM documentation with proven community steps for Proxmox. Whonix consists of two parts: the Gateway (which runs Tor) and the Workstation (where you do your work).

Phase 1: Preparation
Download Whonix: Go to the Whonix KVM Download page and download the XFCE or CLI version (usually a .xz file).

Upload to Proxmox: Upload the downloaded file to your Proxmox host (via SFTP or the shell).

Extract the Images:
Open the Proxmox shell and run:

Bash
# Decompress the archive
unxz Whonix-Xfce-*.libvirt.xz
# Extract the qcow2 files
tar -xvf Whonix-Xfce-*.libvirt
You should now have two .qcow2 files: one for the Gateway and one for the Workstation.

Phase 2: Network Configuration
Whonix requires an isolated internal network so the Workstation can only communicate with the Gateway.

In the Proxmox Web UI, go to System > Network.

Click Create > Linux Bridge.

Name: vmbr10 (or any free bridge ID).

IPv4/IPv6: Leave empty.

Bridge ports: Leave empty (this makes it an isolated internal switch).

Comment: Whonix Internal.

Apply the configuration.

Phase 3: Create the Virtual Machines
1. The Whonix-Gateway
General: Name it Whonix-Gateway, VM ID (e.g., 100).

OS: Select "Do not use any media".

System: Set Graphics card to VirtIO-GPU.

Disks: Delete the default disk (we will import the Whonix image later).

CPU: At least 2 cores. Type: host or x86-64-v2-AES.

Memory: 2048 MB.

Network: * NIC 1: Attach to vmbr0 (your internet-facing bridge). Model: VirtIO (paravirtualized).

NIC 2: Go to the VM's Hardware tab after creation and add a second NIC. Attach this to vmbr10 (the isolated bridge created in Phase 2).

2. The Whonix-Workstation
General: Name it Whonix-Workstation, VM ID (e.g., 101).

OS: Select "Do not use any media".

System: Set Graphics card to VirtIO-GPU.

Disks: Delete the default disk.

CPU: At least 2-4 cores. Type: host or x86-64-v2-AES.

Memory: 4096 MB.

Network: * NIC 1: Attach to vmbr10 (the isolated bridge). Important: Do NOT attach the Workstation to vmbr0.

Phase 4: Import the Disks
Return to the Proxmox shell to import the .qcow2 images into the VM configurations. Replace 100/101 with your VM IDs and local-lvm with your storage name.

Bash
# Import Gateway Disk
qm importdisk 100 Whonix-Gateway-*.qcow2 local-lvm

# Import Workstation Disk
qm importdisk 101 Whonix-Workstation-*.qcow2 local-lvm
After importing, attach the disks in the Web UI:

Select the VM > Hardware.

Double-click the Unused Disk.

Set the Bus/Device to SCSI 0.

Go to the Options tab and update the Boot Order to prioritize the new SCSI disk.

Phase 5: Final Adjustments & Boot
Gateway Boot: Start the Gateway first. On the first boot, it will run the "Whonix Setup" wizard. Let it connect to Tor and finish updates.

Workstation Boot: Start the Workstation. It should automatically receive an internal IP (10.152.152.11) and route all traffic through the Gateway.

Check Connection: Run the whonixcheck (or "System Check") tool on both VMs to ensure everything is configured correctly.

Pro-Tips from the Forum/Wiki:
Entropy: Whonix is sensitive to entropy. Ensure "VirtIO RNG" is added to both VMs' hardware if you experience slow boots or lag.

Display: If the mouse feels sluggish, ensure you are using the VirtIO-GPU and consider using the SPICE protocol if you have the client installed.

Passwords: The default user is user. Depending on the version, it may log in automatically or use the default password changeme. You should change this immediately using the passwd command.
