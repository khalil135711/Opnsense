# Download OPNsense On Mac:
Open the official download page:
Download OPNsense: https://opnsense.org/download/
## Select:
  - Architecture: amd64
  - Image type: dvd
  - Mirror: Germany
Download the ISO file (.iso.bz2).

## Extract the OPNsense ISO
After downloading:
1. Open Finder.
2. Go to Downloads.
3. Find the file ending in .iso.bz2.
4. Double-click it to extract it.
   
## Open VirtualBox:
<img width="1366" height="781" alt="Bildschirmfoto 2026-11-19 um 18 09 20" src="https://github.com/user-attachments/assets/afdeafd1-5b27-4427-8ed7-fb2163bc459f" />
## Step 3 – Configure OPNsense:
Recommended virtual machine settings‼️
| Setting      | Value       |
|--------------|-------------|
| RAM          | 4 GB        |
| CPU          | 2 cores     |
| Hard disk    | 20 GB       |
| Network      | 2 adapters  |
| Installation | ISO         |

## Create your virtual machine
Open VirtualBox.
1. Click New.
2. Enter the name: OPNsense-Lab.
3. Type: BSD.
4. Version: FreeBSD (64-bit).
5. RAM: 4096 MB (4 GB).
6. Processors: 2 CPUs.
7. Create a virtual hard disk:
   - Type: VDI
   - Storage: Dynamically allocated
   - Size: 20 GB
## Configure the network
This is an important step. We will isolate your practice firewall from your real home network.

Select your VM and click Settings → Network.

<img width="842" height="533" alt="image" src="https://github.com/user-attachments/assets/2c574fd0-384d-4f9e-8ac8-dc3b9734c47e" />

Adapter 1 – LAN
- Enable Network Adapter.
- Attached to: Host-only Adapter.
- Name: Select the available VirtualBox host-only network.
Adapter 2 – WAN
- Enable Network Adapter.
- Attached to: NAT.

  Ps: Do not use Bridged Adapter for this exercise.

## Install OPNsense
Start the virtual machine.
Wait for OPNsense to boot.
When the login prompt appears, enter: 
- Username: installer
- Password: opnsense

Follow the installation wizard.

  1-Choose the default keyboard layout.
  2-Choose UFS for the filesystem (simple for this lab).
  3-Select the virtual hard disk (ada0).
  4-Confirm installation.
  5-Set a new root password.



Complete installation and reboot.
## Setup GUI :
### after a login please choose 
-the option: 2

<img width="887" height="447" alt="Bildschirmfoto 2026-11-19 um 22 35 27" src="https://github.com/user-attachments/assets/3907ddad-1b41-4b98-b519-55a092942edf" />

- then enter 1:
<img width="887" height="447" alt="Bildschirmfoto 2026-11-19 um 22 36 45" src="https://github.com/user-attachments/assets/31c464fd-4eb3-4440-bd57-9465bab42567" />

<img width="896" height="497" alt="Bildschirmfoto 2026-11-19 um 23 23 34" src="https://github.com/user-attachments/assets/dbb94f55-2d1c-4ef9-8774-86a2f9d3d6a9" />

<img width="1920" height="1106" alt="Bildschirmfoto 2026-11-19 um 23 22 23" src="https://github.com/user-attachments/assets/74c4d2ab-2414-4e75-9add-2c2c78bce79e" />


#### Here are some of the critical elements of the OPNsense user interfaces in the menu bar.
##### Lobby:
The OPNsense Lobby menu is a special menu that provides access to a few
basic features, such as the dashboard, license, password, and logout. It is designed
to be a quick and easy way to access these features without having to navigate
through the main menu system.
##### Dashboard: 
This menu provides a high-level overview of the system status, including
information about CPU usage, memory usage, and network traﬃc.
##### Reporting: 
This menu provides access to tools for generating reports about the
OPNsense system and network, such as firewall reports and traﬃc reports.
##### System: 
This menu provides access to settings for the OPNsense system, such as
the hostname, time zone, and networking.
##### Interfaces: 
The Interfaces menu in OPNsense provides access to settings for the
network interfaces on your system. You can use this menu to configure the IP
addresses, routing, and other settings for your network interfaces.
##### Firewall: 
This menu provides access to settings for the OPNsense firewall, such as
rules, NAT, and port forwarding.
##### VPN: 
This menu provides access to settings for the OPNsense VPN server, such as
protocols, users, and certificates.
##### Services: 
This menu provides access to settings for various OPNsense services,
such as the DHCP server, DNS server, and web server.
##### Power: 
The Power menu in OPNsense provides access to options for shutting down
or restarting your system. You can also use this menu to schedule a shutdown or
restart.
##### Help: 
This menu provides access to the OPNsense documentation and community
forum.



