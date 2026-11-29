# WireGuard VPN Setup on OPNsense Firewall 
### Create Instance :
VPN > Wireguard > Instances

<img width="1917" height="586" alt="Bildschirmfoto 2026-11-29 um 23 00 27" src="https://github.com/user-attachments/assets/8b0b1037-dfb9-4ca8-bee2-d5a120b575f5" />
<img width="1917" height="749" alt="Bildschirmfoto 2026-11-29 um 23 01 10" src="https://github.com/user-attachments/assets/35de84ab-5ca7-499d-bb3a-61c6cea2c5ae" />

to generetae The keys click On the sign *️⃣
<img width="1917" height="749" alt="Bildschirmfoto 2026-11-29 um 23 05 04" src="https://github.com/user-attachments/assets/6206d9c1-0651-48a0-b765-006d58f3a0d9" />
<img width="1917" height="749" alt="Bildschirmfoto 2026-11-29 um 23 08 51" src="https://github.com/user-attachments/assets/48c42991-da96-4660-a784-683913ca82d3" />

Now go to peer generator :
 Enable WireGuard and apply 
### iNTERFACES aSSIGNMENTS:
Go to Interfaces > Assignments

<img width="1917" height="749" alt="Bildschirmfoto 2026-11-29 um 23 20 54" src="https://github.com/user-attachments/assets/abb2e1de-536d-46ce-bdde-490b454a3a4f" />
and save 

### Configuring Firewall rules :
Firewall > rules > wan
<img width="1917" height="749" alt="Bildschirmfoto 2026-11-29 um 23 26 16" src="https://github.com/user-attachments/assets/7aa58038-fbea-4fdd-8287-6dc32c48d402" />
Create or add a New Rule: +

<img width="1917" height="1120" alt="Bildschirmfoto 2026-11-29 um 23 34 08" src="https://github.com/user-attachments/assets/dcd52b75-d68a-4179-aff4-af0153396661" />


Please don't forgot : 
- To set the interface to WAN 
- the Protocole to UDP
- Destination to WAN adresse
- and save or apply at the end!

### Enabling the Tunel 'Tun0' Interface 
<img width="1917" height="1120" alt="Bildschirmfoto 2026-11-29 um 23 50 06" src="https://github.com/user-attachments/assets/fa7ebddd-b7ef-4dc0-94cd-2c9135fef902" />
### Applying NAT
Firewall > NAT > Outbound
change the IP that you need to use it with VPN X.X.X.0 -> the all network
<img width="1260" height="678" alt="Bildschirmfoto 2026-11-30 um 00 14 25" src="https://github.com/user-attachments/assets/331b8986-1372-424a-937a-7d5695a5ac46" />

### Peer Creation
