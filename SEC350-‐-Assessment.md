## Your Systems

<img width="298" height="96" alt="image" src="https://github.com/user-attachments/assets/2d2789b7-d365-4fa1-a1b1-6d4ff0748241" />

## New Passwords

<img width="624" height="131" alt="image" src="https://github.com/user-attachments/assets/3c162ca5-8ce7-42f9-b001-ce1b34aeeb64" />

## Overview

<img width="654" height="500" alt="image" src="https://github.com/user-attachments/assets/03201d8c-c254-43d4-85e2-106272100a66" />

* RW is gone; reuse that WAN IP address for Traveler
* FW1 is gone; reuse WAN IP for Edge01 and configure interfaces just as you did for FW1
* Web01 is history; replaced with a new Nginx web server using same IP as Web01
* You have a new server to assign DHCP addresses within the LAN (pick your own IP in the LAN segment)
* WKS01 obtains a leased IP from DHCP

## Network Assignments

You will see your new systems in the IP Assignments spreadsheet  on the home page of our Canvas shell (likely next to the old ones).  Be very careful with your WAN ip addresses (edge01's eth0 interface and Travelers interface).  Use your assigned IP and no one else's.

<img width="1376" height="147" alt="image" src="https://github.com/user-attachments/assets/6e37056f-8d57-4703-8388-c2aa9bf00a20" />

## edge01 - Network Configuration

Add three network interfaces; one for WAN, LAN, and DMZ. On the WAN interface, the upstream gateway and DNS should be assigned to the class gateway: 10.0.17.2

## edge01 routing requirements

* Set your Hostname to edge01-your name
* Configure gateway, dns and all three ip addresses
* Set NAT source rules so that DMZ and LAN hosts are masqueraded by the WAN interface, don't forget to include the MGMT source network
* Forward DNS requests from DMZ and LAN interfaces and their networks.  Don't forget to also accept MGMT traffic.
* on edge01 Add RIP, advertising the DMZ Network (you may need to restart fw-mgmt for this relationship to work)

### STEP 1 — Configure edge01 interfaces (VyOS)

 Login to edge01

`configure`

**Set hostname**

`set system host-name edge01-joseph`

<img width="434" height="43" alt="image" src="https://github.com/user-attachments/assets/14d5aaae-59f1-4ead-b19e-7958faf9258b" />

**WAN (eth0)**

`set interfaces ethernet eth0 address 10.0.17.125/24`

<img width="612" height="32" alt="image" src="https://github.com/user-attachments/assets/e08d40c6-3390-4795-9576-efd3adeb32b1" />

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

<img width="669" height="24" alt="image" src="https://github.com/user-attachments/assets/f0bb90df-fc6f-4151-9ee9-cfb8048146f8" />

`set system name-server 10.0.17.2`

<img width="392" height="41" alt="image" src="https://github.com/user-attachments/assets/6b7bd208-abfb-4843-875b-d3bf358237f2" />

**DMZ (eth1)**

`set interfaces ethernet eth1 address 172.16.50.2/29`

<img width="627" height="31" alt="image" src="https://github.com/user-attachments/assets/264649fa-a705-4bfa-b60f-9f7559baaab0" />

**LAN (eth2)**

`set interfaces ethernet eth2 address 172.16.150.2/24`

<img width="634" height="30" alt="image" src="https://github.com/user-attachments/assets/6d80d4b0-f85a-4e62-b894-b8d481cf25d2" />

Commit

`commit`

`save`

`exit`

stop here and make sure `show interfaces` works.

<img width="468" height="421" alt="image" src="https://github.com/user-attachments/assets/8ca10093-c224-4649-a72f-17ce361485f3" />

### STEP 2 — NAT (required for LAN + DMZ internet)

Back into config

**configure**

`set nat source rule 10 outbound-interface name eth0`

`set nat source rule 10 source address 172.16.50.0/29`

`set nat source rule 10 translation address masquerade`

<img width="881" height="146" alt="image" src="https://github.com/user-attachments/assets/4af45e90-6cd7-4048-a429-4abe2ad74e5d" />

`set nat source rule 20 outbound-interface name eth0`

`set nat source rule 20 source address 172.16.150.0/24`

`set nat source rule 20 translation address masquerade`

<img width="887" height="150" alt="image" src="https://github.com/user-attachments/assets/38f374fb-f0a6-4c98-8e4e-38cc26a94c9e" />

Commit

`commit`

`save`

`exit`

### STEP 3 — Default route + DNS + verify (edge01)

Back into config

`configure`

Set gateway

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

Set DNS

`set system name-server 10.0.17.2`

Commit

`commit`

`save`

`exit`

( I Already Did This x_x) Sorry!

**Test routing**

Ping gateway

`ping 10.0.17.2`

<img width="759" height="227" alt="image" src="https://github.com/user-attachments/assets/170dd5b1-8369-4c02-a44e-5d9384d52734" />

(Success 😃)

Check interfaces

`show interfaces`

You should see:

<img width="837" height="209" alt="image" src="https://github.com/user-attachments/assets/33824b14-e35b-46a4-99df-7fc7c4d31b3f" />

####STEP 4 — Configure nginx networking

**4.1 — Check VM network first (VERY IMPORTANT)**

Open nginx VM settings → Network Adapter

It must be:

<img width="400" height="25" alt="image" src="https://github.com/user-attachments/assets/c603b11e-b0c8-475a-bb84-effc6774bc6c" />

**SEC350-DMZ**

NOT WAN

NOT LAN

NOT NAT

If wrong → fix it before continuing.

**4.2 — Login to nginx**

Open terminal and edit netplan

`sudo nano /etc/netplan/00-installer-config.yaml`

Put exactly this:

<img width="618" height="180" alt="image" src="https://github.com/user-attachments/assets/2307b197-85ee-4d81-afc5-22fc049de1bd" />

Save

`CTRL+X`

`Y`

`ENTER`

Apply

`sudo netplan apply`

### 4.3 — Test connection to firewall

`ping 172.16.50.2`

<img width="419" height="183" alt="image" src="https://github.com/user-attachments/assets/3109c612-05de-4d8e-8a76-337b36ee53e3" />

(Success 😃)

### 4.4 — Test internet (must work before firewall)

`ping champlain.edu`

<img width="389" height="134" alt="image" src="https://github.com/user-attachments/assets/d47e73d6-16fa-4fda-8e85-d758c0f9ce0a" />

(Success 😃)

This is required before firewall rules.

## STEP 5 — Install nginx

Still on nginx

`sudo apt update`

<img width="498" height="61" alt="image" src="https://github.com/user-attachments/assets/cf6ca65d-bda1-4623-b0b8-9af6da8407ec" />

`sudo apt install nginx -y`

<img width="615" height="186" alt="image" src="https://github.com/user-attachments/assets/2f5b2b05-3508-468c-8866-1ed3fce4ccf6" />

Remove default page

`sudo rm /var/www/html/index.nginx-debian.html`

Create page

`sudo nano /var/www/html/index.html`

Put

**nginx-joseph**

Save

Restart nginx

`sudo systemctl restart nginx`

Test

`curl localhost`

Must show nginx-joseph

<img width="349" height="60" alt="image" src="https://github.com/user-attachments/assets/bd216c65-04de-4cb0-81a4-c5e161960e9c" />

## STEP 6 — Configure traveler network

On traveler

Set manually:

IP

`10.0.17.25`

Mask

`255.255.255.0`

Gateway

`10.0.17.2`

DNS

`10.0.17.2`

<img width="369" height="425" alt="image" src="https://github.com/user-attachments/assets/589f693c-f624-40b6-8008-b726b7e15f53" />

Test

`ping 10.0.17.125`

Must work.

<img width="435" height="229" alt="image" src="https://github.com/user-attachments/assets/f19ffe79-8427-42f9-9c81-4adc1363ce91" />

### STEP 7 — Port forwarding (edge01)

On edge01

`configure`

`set nat destination rule 100 inbound-interface name eth0`

`set nat destination rule 100 protocol tcp`

`set nat destination rule 100 destination port 80`

`set nat destination rule 100 translation address 172.16.50.3`

`set nat destination rule 100 translation port 80`

<img width="956" height="275" alt="image" src="https://github.com/user-attachments/assets/88da0bc2-8952-4414-a229-82b781911240" />

Commit

`commit`

`save`

`exit`

Test from traveler browser

**http://10.0.17.125**

Must show nginx page.

<img width="926" height="141" alt="image" src="https://github.com/user-attachments/assets/fefd16ae-fcdb-4093-b9df-a056e9928436" />

## Deliverable 1 (nginx sudo + ping)

<img width="633" height="194" alt="image" src="https://github.com/user-attachments/assets/a71dcbee-cdc3-4e58-89c2-721ceadc0196" />

### STEP 8 — Zones + WAN→DMZ firewall (one commit)

On edge01:

`configure`

**Create WAN→DMZ ruleset**

`set firewall ipv4 name WAN-TO-DMZ default-action drop`


`set firewall ipv4 name WAN-TO-DMZ rule 10 action accept`

`set firewall ipv4 name WAN-TO-DMZ rule 10 state established`

`set firewall ipv4 name WAN-TO-DMZ rule 10 state related`

`set firewall ipv4 name WAN-TO-DMZ rule 20 action accept`

`set firewall ipv4 name WAN-TO-DMZ rule 20 protocol tcp`

`set firewall ipv4 name WAN-TO-DMZ rule 20 destination address 172.16.50.3`

`set firewall ipv4 name WAN-TO-DMZ rule 20 destination port 80`

<img width="723" height="338" alt="image" src="https://github.com/user-attachments/assets/4d193e4b-51c1-4be7-846e-ab9d599cfc8f" />

**Create DMZ→WAN ruleset (add now so return traffic works)**

`set firewall ipv4 name DMZ-TO-WAN default-action drop`

`set firewall ipv4 name DMZ-TO-WAN rule 10 action accept`

`set firewall ipv4 name DMZ-TO-WAN rule 10 state established`

`set firewall ipv4 name DMZ-TO-WAN rule 10 state related`

`set firewall ipv4 name DMZ-TO-WAN rule 20 action accept`

`set firewall ipv4 name DMZ-TO-WAN rule 20 protocol icmp`

<img width="719" height="209" alt="image" src="https://github.com/user-attachments/assets/d1420533-cdab-4a60-87bc-9eb60ddcf11e" />

**Create zones**

`set firewall zone WAN interface eth0`

`set firewall zone DMZ interface eth1`

`set firewall zone LAN interface eth2`

<img width="518" height="105" alt="image" src="https://github.com/user-attachments/assets/dd3a03d7-826d-4ec4-aa96-a75f0a1bcb94" />

**Attach rules**

`set firewall zone DMZ from WAN firewall name WAN-TO-DMZ`

`set firewall zone WAN from DMZ firewall name DMZ-TO-WAN`

<img width="703" height="52" alt="image" src="https://github.com/user-attachments/assets/b0bea6dc-e323-41d6-a720-4983d4782c76" />

Commit everything at once

`commit`

`save`

`exit`

<img width="251" height="89" alt="image" src="https://github.com/user-attachments/assets/3d38f45f-380e-4362-9586-af27c9c68abd" />

Test

From traveler:

http://10.0.17.125

<img width="356" height="142" alt="image" src="https://github.com/user-attachments/assets/6200280b-dba6-4cb5-8703-807b5be0e1ae" />

### STEP 9 — WAN → LAN firewall

On edge01:

`configure`

**Create ruleset**

`set firewall ipv4 name WAN-TO-LAN default-action drop`

`set firewall ipv4 name WAN-TO-LAN rule 10 action accept`

`set firewall ipv4 name WAN-TO-LAN rule 10 state established`

`set firewall ipv4 name WAN-TO-LAN rule 10 state related`

<img width="720" height="180" alt="image" src="https://github.com/user-attachments/assets/5f00b3f6-ea3d-4029-9fd4-3b57222c7df8" />

**Attach to zone**

`set firewall zone LAN from WAN firewall name WAN-TO-LAN`

<img width="690" height="41" alt="image" src="https://github.com/user-attachments/assets/fe2ad6a1-6262-430e-839f-089a8db5f8d9" />

Commit

`commit`

`save`

`exit`

**Test after STEP 9**

Test browser again:

http://10.0.17.125

Test ping from traveler:

<img width="433" height="136" alt="image" src="https://github.com/user-attachments/assets/e6da0dc6-b364-4e64-8da0-39fdf65e0740" />

ping 10.0.17.125

<img width="483" height="230" alt="image" src="https://github.com/user-attachments/assets/23edd9d4-4cef-43a2-aa46-43798eaddf01" />

### STEP 10 — LAN → WAN firewall

On edge01:

`configure`

**Create ruleset**

`set firewall ipv4 name LAN-TO-WAN default-action accept`

<img width="721" height="57" alt="image" src="https://github.com/user-attachments/assets/f11cbc05-da8b-4ad4-9f88-3adecb0bf1d7" />

**Attach to zone**

`set firewall zone WAN from LAN firewall name LAN-TO-WAN`

<img width="719" height="52" alt="image" src="https://github.com/user-attachments/assets/0ccf11ed-c8a0-4378-821d-3c0ece1428dc" />

Commit

`commit`

`save`

`exit`

### STEP 11 — DNS Forwarding on edge01

On edge01:

`configure`

Add DNS forwarding for LAN + DMZ

`set service dns forwarding listen-address 172.16.150.2`

`set service dns forwarding listen-address 172.16.50.2`

`set service dns forwarding allow-from 172.16.150.0/24`

`set service dns forwarding allow-from 172.16.50.0/29`

<img width="721" height="154" alt="image" src="https://github.com/user-attachments/assets/7af92305-67fc-4c4c-928a-4a0e07c83faa" />

Use class DNS upstream:

`set service dns forwarding name-server 10.0.17.2`

<img width="721" height="53" alt="image" src="https://github.com/user-attachments/assets/59b79a17-a261-4358-8323-2e9916a8e224" />

Commit

`commit`

`save`

`exit`

<img width="303" height="80" alt="image" src="https://github.com/user-attachments/assets/5e0ac16c-24da-4dc7-bcd5-a48dd9286466" />

























