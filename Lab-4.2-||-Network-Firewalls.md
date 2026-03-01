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

Then do: 

<img width="722" height="237" alt="image" src="https://github.com/user-attachments/assets/f66a361f-4368-4b1b-899d-58eb914bd810" />

Try to connect via http, the connection should still fail:

<img width="740" height="133" alt="image" src="https://github.com/user-attachments/assets/deb1ff34-c513-44c3-9e97-fdc7a95706ac" />

This time the failure is due to another firewall.  **The communication was stopped on the way back out, not on the way in.  We need to explicitly tell the DMZ-TO-WAN firewall to allow established connections initiated from the WAN back out again.**  The following log shows the DMZ-TO-WAN default drop at work here.

<img width="721" height="81" alt="image" src="https://github.com/user-attachments/assets/446cbe10-bb84-4521-b3d7-bc6a5cacfe8b" />

**Step 3: Allowing established connections back out again**

The following screenshot shows an updated DMZ-to-WAN firewall rule that will allow connections that were let in the door, back out again.

<img width="1020" height="386" alt="image" src="https://github.com/user-attachments/assets/0482a645-eb65-40ba-a2d7-940a952ed331" />

Run:

`show firewall ipv4 name DMZ-to-WAN`

<img width="1019" height="270" alt="image" src="https://github.com/user-attachments/assets/a978b05f-c361-4a93-b9c7-9e7fbc62d7b2" />

💡We will reserve rule 1 for two conditions.  The first is to allow established connections back out again; the second would be to have an open rule that allows all connections.  Typically, this would be the only rule in such a firewall.

Deliverable 2:  Take a screenshot similar to the one below that shows a failed wget or curl (1) followed by a successful connection to your web server.  Make sure you've deleted the default welcome.conf file, you've restarted httpd and have added a simple index.html banner as shown in (2). 

Go to **web01**:

<img width="432" height="125" alt="image" src="https://github.com/user-attachments/assets/d9e58a1e-e4ef-44e3-8f75-710cd45eaac5" />

Do this: 

<img width="337" height="33" alt="image" src="https://github.com/user-attachments/assets/b5c23e4c-0b9d-41f5-b10c-628a00c84e6e" />

Then do this:

<img width="404" height="32" alt="image" src="https://github.com/user-attachments/assets/55d0dc60-5815-4f62-b4ce-bae0501fbbb2" />

Add this inside, then save it: 

<img width="972" height="633" alt="image" src="https://github.com/user-attachments/assets/65f1c958-683d-4b93-bae4-862ba3c4a653" />

Restart httpd:

<img width="856" height="374" alt="image" src="https://github.com/user-attachments/assets/48ef37a0-5d27-4ff9-be1f-b2fed335d623" />

Go to rw01 and do this for your Deliverable:

<img width="975" height="488" alt="image" src="https://github.com/user-attachments/assets/d7cc077d-4e7e-49ec-9c86-3ddeb959d501" />

**Step 4: DMZ and LAN Traffic Firewalls**

We are going to continue our firewalling by creating default firewalls for LAN and DMZ and link them to zone policies.  The completed DMZ and LAN zones should look like this.

**Firewalls**

<img width="928" height="73" alt="image" src="https://github.com/user-attachments/assets/ff08b2a4-6fb4-400c-a9a1-c12cc92a1ca6" />

<img width="956" height="122" alt="image" src="https://github.com/user-attachments/assets/45424ca6-ab7a-44ab-9ee5-efd181fb7b88" />

<img width="945" height="111" alt="image" src="https://github.com/user-attachments/assets/ebf6e86b-31b4-4cc4-81d9-e2df4902723e" />

<img width="938" height="141" alt="image" src="https://github.com/user-attachments/assets/89921f0d-7e5c-4bf2-a5de-b9c471612820" />











































