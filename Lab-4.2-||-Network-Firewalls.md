## Pre-requisites

Make sure you can do the following before progressing in the lab (this step is extremely important for the success of your lab).

* rw01 can ping web01 via its static route, rw01 can browse to web01

<img width="2554" height="866" alt="image" src="https://github.com/user-attachments/assets/27b5d82b-1469-4296-aefa-5654eb42fb9e" />

* wks01 can browse web01

<img width="1025" height="829" alt="image" src="https://github.com/user-attachments/assets/43cc8a80-fa20-44ca-814b-4f0c323dda37" />

* wks01 can browse wazuh 

<img width="1009" height="759" alt="image" src="https://github.com/user-attachments/assets/fddfbd1f-a377-41b5-aaa9-a58881490713" />

* web01 can ping wazuh

<img width="579" height="202" alt="image" src="https://github.com/user-attachments/assets/b19d1824-3930-4ac9-806a-9f7c5f671c21" /

## Task 1: Configuring fw01

`set firewall zone WAN`

`set firewall zone DMZ`

`set firewall zone LAN`

`set firewall zone WAN member interface eth0`

`set firewall zone DMZ member interface eth1`

`set firewall zone LAN member interface eth2`

commit save

<img width="985" height="540" alt="image" src="https://github.com/user-attachments/assets/727fa056-fa41-4d9c-92ba-6dde10557478" />

## Task 2: Creating default drop and log rules across fw01

**Step 1: WAN and DMZ firewalls**

Observe and repeat the following commands.  In the shot below, we have created firewalls for WAN to DMZ and DMZ to WAN, we are going to lock them down with a default drop directive, and we will log violations of the firewall rules.  We have also assigned firewalls to the respective direction of communication between zones.

**Firewalls for WAN and DMZ**

<img width="893" height="201" alt="image" src="https://github.com/user-attachments/assets/8de00226-3fd6-4ecb-97af-4e5f47a66c11" />

**Assigning Firewalls to Zones**

<img width="961" height="202" alt="image" src="https://github.com/user-attachments/assets/fb4151cb-4d21-4080-83e2-0ecc17ceda3f" />

Attempt to connect to web01 via rw01, & it should fail:

<img width="458" height="113" alt="image" src="https://github.com/user-attachments/assets/2f8846d9-024a-4f71-8685-4304558b0482" />

On fw01, monitor your firewall logs with the following command:

`tail -f /var/log/messages.1 | grep WAN`

If that dosnt work, try this command

`sudo journalctl -k -f | grep WAN_`

**Deliverable 1:  Provide a screenshot showing a [WAN-TO-DMZ-default-D]  log entry similar to the one above.**

<img width="1397" height="129" alt="image" src="https://github.com/user-attachments/assets/88a6c75b-6aaa-45b9-ad26-d82843580d47" />

**Step 2: Allow http inbound**

Allow http traffic from the WAN to the DMZ based web01 using the following syntax, remember you use your IP address for web01.

Using what you know about VyOS syntax, figure out how to append rule 10 to the WAN-to-DMZ firewall

configure

`set firewall ipv4 name WAN-to-DMZ rule 10 action accept`

`set firewall ipv4 name WAN-to-DMZ rule 10 description "allow http from WAN to DMZ"`

`set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3`

`set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80`

`set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp`

`commit`

`save`

`exit`

<img width="721" height="399" alt="image" src="https://github.com/user-attachments/assets/6d3c812b-2388-4a4d-93b9-ae79b1e674d1" />





















