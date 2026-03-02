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

**Firewall Setup**

<img width="497" height="139" alt="image" src="https://github.com/user-attachments/assets/e7d57af7-59ab-4d8c-90e8-76527e451b0d" />

DO NOT RUN LAST COMMAND IN PIC ABOVE

<img width="495" height="137" alt="image" src="https://github.com/user-attachments/assets/2913840a-2208-49dd-81fc-8d2a054a412c" />

**Firewalls**

<img width="738" height="430" alt="image" src="https://github.com/user-attachments/assets/61420a5e-4e3e-46fc-a7c7-501e21feaf76" />

I kind of went ahead. Your output, which should be different, but this is correct.

**Zones**

<img width="568" height="366" alt="image" src="https://github.com/user-attachments/assets/3b58c34d-289c-4a1d-93a0-13fce0208be9" />

<img width="567" height="256" alt="image" src="https://github.com/user-attachments/assets/e5a3fe2a-fb1d-43ec-92b7-4f5b54baf4c7" />

**Step 5: Wassup with Wazuh?**

Right now, we have firewalls whose only rules are to drop everything (except port 80 to web01 from the WAN).  We are now going to use debugging techniques shown earlier to find out why our Wazuh traffic doesn’t work between DMZ and LAN (actually MGMT, but fw01 does not know about the MGMT network, just the LAN).

The Wazuh server expects clients to connect to it via tcp/1514 and tcp/1515, this is a good connection to start with.  We will examine our logs to see if there are any drop messages for these ports.

<img width="1021" height="113" alt="image" src="https://github.com/user-attachments/assets/ee2cd73b-5446-4bce-b494-a22ab90b9518" />

**Step 6: Allow Wazuh agent communications**

The following firewall rule allows 1514,1515 TCP through the DMZ-to-LAN firewall.

The following are the commands I ran

<img width="509" height="193" alt="image" src="https://github.com/user-attachments/assets/b4d47272-df8c-4044-8059-6e6999e0bc5f" />

<img width="805" height="230" alt="image" src="https://github.com/user-attachments/assets/c8826ff3-7fce-499e-afdf-7d7744ac00bc" />

**Step 7: Allowing established Wazuh traffic back**

Try finding LAN-to-DMZ traffic that has been dropped that has a SPT=1514,1515.  This is a tcp connection, so we need to allow established back through the related firewall (LAN-to-DMZ)

Run these commands:

<img width="1022" height="386" alt="image" src="https://github.com/user-attachments/assets/0e48e42c-79b2-4b40-94ca-cbc8c0ff4387" />

**Deliverable 4.  Provide a screenshot of your new LAN-to-DMZ rule 1 that allows established connections back through the LAN-to-DMZ firewall.**

<img width="768" height="142" alt="image" src="https://github.com/user-attachments/assets/69e1c4cf-8399-4a23-a886-f02635d67606" />

**Step 8: Configure LAN-TO-WAN Firewall**

We are receiving complaints from our Burlington-based employees because they cannot surf the internet or listen to Spotify.  It is also likely that CRD is no longer working.  We need to allow clients to initiate any connections to the WAN.  This one requirement can be the Achilles Heel of network security.  Clients in this zone typically need to initiate connections in a very permissive manner to do their jobs.  We may need to look at supplementary host based controls and restrictive web proxies later.

Create a default LAN to WAN firewall and associate it with the appropriate zone policy.  This firewall will have only one rule allowing LAN clients to initiate WAN connections.

The completed LAN-TO-WAN firewall looks like:

Run these:

<img width="950" height="355" alt="image" src="https://github.com/user-attachments/assets/b6bec735-a343-49f1-84ca-f315c6314616" />

**Step 9: Configure WAN-TO-LAN Firewall**

Create the WAN-TO-LAN firewall, link it to the appropriate zones and allow established connections back from WAN to LAN

Commands I ran:

<img width="1018" height="220" alt="image" src="https://github.com/user-attachments/assets/ea4bb3ce-8c15-4758-b788-8b86f3b77b05" />

Continue:

<img width="1016" height="248" alt="image" src="https://github.com/user-attachments/assets/b3592a44-04ba-422b-9441-cbb7f093adde" />

**Deliverable 5:  Submit a screenshot showing a LAN-TO-WAN browsing session between wks01 and champlain.edu**

<img width="1005" height="770" alt="image" src="https://github.com/user-attachments/assets/9b73e2e9-96e2-4366-ba13-15978adca84d" />

**Step 10: Configure LAN to DMZ Firewall**

As communication between LAN and DMZ is currently broken, we need to create a firewall, assign to the appropriate zone policy and adjust it to only allow the traffic we want to go through.  We want wks01 to be able to browse to web01 and we want mgmt01 to ssh into anything on the DMZ.

With that in mind, create firewall rules on LAN-TO-DMZ that allows 
* 80/tcp from LAN to web01.
* 22/tcp from mgmt01 to the DMZ

Run these commands:

<img width="1017" height="331" alt="image" src="https://github.com/user-attachments/assets/0631b610-ac28-479d-ad19-b06a664c65c3" />

Continue:

<img width="1018" height="502" alt="image" src="https://github.com/user-attachments/assets/40048fd4-9665-4ad2-976b-69179e959644" />

**Deliverable 6:  Screenshot showing web session between wks01 and web01.**

<img width="1024" height="456" alt="image" src="https://github.com/user-attachments/assets/4ad8149b-e1a9-4046-8113-742d959afc60" />

Deliverable 7.  ssh into web01 from using the username testwazuhafterfirewall.  Attempt this until the session is closed by web01. Provide a screenshot similar to the one below that shows a related security event in wazuh, after fw1 was configured.

<img width="1289" height="877" alt="image" src="https://github.com/user-attachments/assets/4c4c66bf-ea48-4f0e-8db8-2cc375559f6e" />

Go to **fw-mgmt**:

## Task 2: Configuring fw-mgmt**

Now that you have the basics of zone and firewall configuration under your belt, you are going to use the techniques shown above in the configuration of fw-mgmt.

**Create LAN and MGMT zones on fw-mgmt**

Create both zones and assign the correct interfaces and firewalls.

My Commands:

<img width="722" height="305" alt="image" src="https://github.com/user-attachments/assets/2462e3ba-fa68-4ec6-81ec-fed37f595250" />

Continue:

<img width="694" height="33" alt="image" src="https://github.com/user-attachments/assets/7e418e76-d802-4aef-8a13-b1349bc3d03b" />

<img width="723" height="82" alt="image" src="https://github.com/user-attachments/assets/8c4b66b1-38e2-4c48-82ab-3310c80fde9f" />

Continue:

<img width="720" height="180" alt="image" src="https://github.com/user-attachments/assets/2e72113a-4e94-4161-8b52-cc47bc4b0f5b" />

Continue:

<img width="723" height="228" alt="image" src="https://github.com/user-attachments/assets/047b9955-fbbe-4800-874c-542a4db5a030" />

Continue:

<img width="721" height="226" alt="image" src="https://github.com/user-attachments/assets/68c3583b-9614-41cf-b4d1-59e5b3421989" />

Continue:

<img width="720" height="115" alt="image" src="https://github.com/user-attachments/assets/badc837c-c729-4ce8-b08c-7e652234fc29" />

Continue:

<img width="725" height="96" alt="image" src="https://github.com/user-attachments/assets/50481042-796a-4ac6-b6fd-4fa601db10d5" />

Continue:

<img width="714" height="85" alt="image" src="https://github.com/user-attachments/assets/9e981d58-3632-43cf-9432-4e147c756f2c" />

Continue:

<img width="719" height="257" alt="image" src="https://github.com/user-attachments/assets/efc85892-2b06-447d-9a27-efb38bdf8494" />

**Deliverable 8.  Provide a screenshot similar to the one below**

<img width="1153" height="826" alt="image" src="https://github.com/user-attachments/assets/355851ae-fdb1-480b-9af4-844de4bd4632" />

`ping champlain.edu`

<img width="480" height="187" alt="image" src="https://github.com/user-attachments/assets/17c692ae-dd2f-4fce-a177-182ce3da73c3" />

**Deliverable 9.  Provide the output of: show zone on fw-mgmt**

<img width="922" height="518" alt="image" src="https://github.com/user-attachments/assets/1d0b662c-62ab-48e1-b25e-457beccc41e8" />

<img width="922" height="470" alt="image" src="https://github.com/user-attachments/assets/f0ec3174-31f0-4bc2-817f-9e7c0526856d" />

**Deliverable 10.  Provide the output of: show firewall name LAN-TO-MGMT**

<img width="921" height="349" alt="image" src="https://github.com/user-attachments/assets/998da8f3-6a0d-4e51-8df6-aa52026e55c0" />

**Deliverable 11.  Provide the output of: show firewall name MGMT-TO-LAN**

<img width="927" height="381" alt="image" src="https://github.com/user-attachments/assets/32bcfda8-8f15-47ef-91d1-9fca22a4fce5" />

**Deliverable 12.  From mgmt01, Run an ssh test on web01 with a tag that indicates that this is a test of fw-mgmt.  Take a screenshot of the resulting log within wazuh.**

I had forgotten to add this firewall rule so deliverable 12 would not work unless i added this in:

<img width="923" height="391" alt="image" src="https://github.com/user-attachments/assets/1c87a3fc-152d-4e38-b17b-48a401e386c0" />

<img width="1273" height="852" alt="image" src="https://github.com/user-attachments/assets/25f7fc7c-b8bb-4a3f-9ed2-32168b21690b" />

**Deliverable 13.  You have a good deal to reflect on and document this week (including the last lab).  Make sure you clearly document your week's technical work which includes:**
* Updating vyos
* Configuring RIP
* Firewall Zones creation
* Firewall Rule creation
* Debugging Firewall Blocks
* Exporting vyos configurations

**Deliverable 13 – Weekly Technical Reflection**

**Joseph Mayfield – SYS-265**

This week I worked on updating VyOS, configuring RIP, creating firewall zones, building firewall rules, debugging firewall issues, and exporting configurations.

**Updating VyOS**

I checked the current version of VyOS using:

`show version`

Then I updated the system using:

`add system image`

After installing the new image, I rebooted the router and verified the new version was running.

**What I learned:**

VyOS keeps multiple system images, so updates are safe. You must reboot for the new version to apply.

**Configuring RIP**

I enabled RIP so routers could dynamically share routes instead of using static routes.

In configuration mode, I set RIP on the correct interfaces and added the network:

`set protocols rip interface ethX`

`set protocols rip network 172.16.0.0/16`

Then I committed and saved the changes.

I verified routes using:

`show ip route`

**What I learned:**

RIP automatically shares routing information, but it only works if interfaces and networks are configured correctly.

**Creating Firewall Zones**

I created zones to separate traffic between LAN, WAN, MGMT, and DMZ.

Example:

`set zone-policy zone LAN interface eth1.`

`set zone-policy zone WAN interface eth0`

Then I applied firewall rules between zones.

**What I learned:**

Zones help organize traffic control and improve security by separating networks.

**Creating Firewall Rules**

I created firewall rules to allow specific traffic and block everything else by default.

Example rules:

Allow established connections:

`set firewall ipv4 name LAN-to-WAN rule 1 action accept`

`set firewall ipv4 name LAN-to-WAN rule 1 state established enable.`

Set default drop:

set firewall ipv4 name LAN-to-MGMT default-action drop

**What I learned:**

Rule order matters, and having a default drop rule improves security.

**Debugging Firewall Blocks**

Some traffic was being blocked unexpectedly.

To troubleshoot, I:

Checked rule counters using:

`show firewall ipv4 name LAN-to-MGMT`

* Verified zone assignments

* Confirmed rules were committed and saved

The issue was caused by rule order and missing allow rules.

**What I learned:**

Always check packet counters and rule order when debugging firewall problems.

**Exporting VyOS Configuration**

To back up the configuration, I used:

`show configuration commands`

Then I saved the output to a file for documentation and backup purposes.

**What I learned:**

Exporting configurations is important for documentation, troubleshooting, and disaster recovery.


















































































