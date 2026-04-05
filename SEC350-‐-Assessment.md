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

## edge01 setup

Login on **edge01**

<img width="832" height="232" alt="image" src="https://github.com/user-attachments/assets/3e79ca4f-d81e-44f0-8754-33e879d79d1f" />

First thing to do is setup hostname

<img width="512" height="277" alt="image" src="https://github.com/user-attachments/assets/c6fabfe9-3c32-44e4-8dcc-4b41e46fc7ef" />

Run the reboot command to apply the new hostname and commands you ran

Username should now be edge01-joseph

<img width="827" height="264" alt="image" src="https://github.com/user-attachments/assets/7e4366a0-e811-4dd2-a852-2b69832f1f4d" />

### Now, let's set up the interfaces

<img width="719" height="307" alt="image" src="https://github.com/user-attachments/assets/7654f2d3-8667-4f53-8ef7-35f72bad04ce" />

### Now, set up routing

<img width="720" height="283" alt="image" src="https://github.com/user-attachments/assets/a6152d7e-3e53-40fe-8d62-4e00cdbd52a6" />

### Now, let's set up DNS Forwarding

<img width="721" height="399" alt="image" src="https://github.com/user-attachments/assets/00c8b200-adae-47ff-a9f9-f89e13e072fa" />

### Now we will  set up SSH

<img width="609" height="140" alt="image" src="https://github.com/user-attachments/assets/2fb3321e-efe1-4a68-91c3-8277e88fe232" />

### Now we will do the Firewall rules

**DMZ -> LAN**

<img width="720" height="357" alt="image" src="https://github.com/user-attachments/assets/2bd39149-90b9-44f7-9a76-8de689f2fe70" />

**DMZ -> WAN**

<img width="719" height="147" alt="image" src="https://github.com/user-attachments/assets/f3e2f2ad-8ed6-4e9b-ad96-b55174be7402" />

**LAN -> DMZ**

<img width="722" height="303" alt="image" src="https://github.com/user-attachments/assets/0a6224bd-d14e-4da3-a300-016b65b3b97c" />

<img width="723" height="227" alt="image" src="https://github.com/user-attachments/assets/bccd56de-fe6c-43ea-a8d3-00d2a2d1e630" />

**LAN -> WAN**

<img width="721" height="112" alt="image" src="https://github.com/user-attachments/assets/aa6a642d-0797-4599-9bc0-f3eac5d0d9e4" />

**WAN -> DMZ**

<img width="720" height="342" alt="image" src="https://github.com/user-attachments/assets/6af94af1-1c01-4191-954c-44c1f79d64e9" />

<img width="721" height="182" alt="image" src="https://github.com/user-attachments/assets/2ea905b2-b14e-4bab-97a1-31f02cbb9171" />

**WAN -> LAN**

<img width="720" height="247" alt="image" src="https://github.com/user-attachments/assets/114eae5f-ca46-49be-b7c0-55441e8393e4" />

### Setting up NAT rules

<img width="721" height="404" alt="image" src="https://github.com/user-attachments/assets/fe7b46e2-f9e8-4fee-86f7-03818c313a0d" />

<img width="722" height="179" alt="image" src="https://github.com/user-attachments/assets/4e741305-5d0b-42e6-962a-b1ddcb58f2c7" />

<img width="722" height="179" alt="image" src="https://github.com/user-attachments/assets/d757995d-cfb0-4393-a22b-75eebcaedc62" />

<img width="719" height="294" alt="image" src="https://github.com/user-attachments/assets/4d5c1ac4-7669-400f-acec-890215a0bffc" />

### Setting up Zone policies

<img width="1017" height="566" alt="image" src="https://github.com/user-attachments/assets/6d461eec-76ea-4bdc-9dd2-afbf5975ee02" />

### Forgot to add this below

<img width="1026" height="275" alt="image" src="https://github.com/user-attachments/assets/228027a8-9c26-46de-b420-eb31e1080f2d" />

For now, edge01 is all set up...

## Setting up NGINX

Take a snapshot of your VM

<img width="200" height="21" alt="image" src="https://github.com/user-attachments/assets/ed21ce1f-3a57-4e4d-8298-075321a99bed" />

Set the network adapter to the DMZ network

<img width="402" height="27" alt="image" src="https://github.com/user-attachments/assets/ed19f78e-06f7-4045-8e35-769b987115b6" />

Boot up the NGINX VM and Login

<img width="508" height="160" alt="image" src="https://github.com/user-attachments/assets/45d68357-eef3-476b-8d50-cd7803f97913" />

Add a new user

<img width="445" height="211" alt="image" src="https://github.com/user-attachments/assets/dbeee243-34e6-4f86-ad52-dc0d1de11b09" />

Now, lets set up the network

<img width="318" height="69" alt="image" src="https://github.com/user-attachments/assets/6edd45ac-101e-4c09-b2d3-52a6798dbdd6" />

Put this into the netplan file

<img width="295" height="329" alt="image" src="https://github.com/user-attachments/assets/d3b52a63-6802-4a15-9ce0-084253a0dbbf" />

**CHANGE VERSIONS TO VERSION**

`sudo netplan apply`

Set the hostname

`sudo hostnamectl set-hostname nginx01-(yourname)`

Reboot

<img width="128" height="97" alt="image" src="https://github.com/user-attachments/assets/76f50436-5ba8-4400-8be2-f67cf1c15958" />

Now ping 8.8.8.8

<img width="541" height="214" alt="image" src="https://github.com/user-attachments/assets/ca86ab5c-d7d6-4657-93a4-70977e9dd72e" />

# Deliverable 1.  Nginx:  Screenshot showing the current user's group (id command) and a successful ping from nginx to champlain.edu similar to the one below.  The user should be a member of the sudo group. (Note, this is before your firewall zones are active)

<img width="532" height="173" alt="image" src="https://github.com/user-attachments/assets/9204bdfb-d2d6-4c43-b52e-0f3d3ffa743a" />

### Setting up webpage on nginx01

`sudo apt update`

<img width="594" height="96" alt="image" src="https://github.com/user-attachments/assets/eb19dfe5-36dd-4b88-81d5-7273d4fc7b4d" />

`Sudo apt install -y nginx`

<img width="1061" height="686" alt="image" src="https://github.com/user-attachments/assets/ad583984-1fd3-474c-b2c6-152a70ca6f3c" />

`Sudo systemctl enable nginx`

<img width="864" height="52" alt="image" src="https://github.com/user-attachments/assets/ff04fd40-f097-4e94-a4b9-41df3abc5278" />

`Sudo systemctl start nginx`

<img width="424" height="30" alt="image" src="https://github.com/user-attachments/assets/20fe528d-ec1e-4220-8832-d696b2e4fb3f" />

`Sudo systemctl status nginx`

<img width="1060" height="252" alt="image" src="https://github.com/user-attachments/assets/aa949250-33e2-4755-8320-46e0d3dcb267" />

`Cd /var/www/html`

<img width="608" height="28" alt="image" src="https://github.com/user-attachments/assets/1a44a72e-a2e2-4732-9f01-c9f0440fa99d" />

(Delete whatever is in there and then make a new page called index.html)

<img width="859" height="188" alt="image" src="https://github.com/user-attachments/assets/7b248332-e46a-4ad9-aec9-aedb743e3ed4" />

Let's take a break from nginx01 and go to traveler

## Traveler Setup

Create a Snapshot

<img width="626" height="24" alt="image" src="https://github.com/user-attachments/assets/8e8adc28-edd5-49eb-93cd-75107e275b3f" />

Set the Network device to WAN if you haven't already 

<img width="398" height="26" alt="image" src="https://github.com/user-attachments/assets/124de7aa-c915-40a7-8694-fb7767302758" />

When logged in setup the IP configurations

<img width="399" height="452" alt="image" src="https://github.com/user-attachments/assets/a4e8fedf-b04f-4c40-a869-ddca200b64ce" />

Rename the PC

<img width="682" height="300" alt="image" src="https://github.com/user-attachments/assets/e99cf356-8980-4792-b22e-1592f6a95da7" />

Restart your VM

Create a new User and put it into the **Admin** and **User Groups**

<img width="402" height="380" alt="image" src="https://github.com/user-attachments/assets/df1ea6ce-e610-44f7-bae0-4412eb39f5fc" />

Sign in as the new user

# Deliverable 2.  Screenshot demonstrating port forwarding from your eth0 address on edge01 (10.0.17.XX) to nginx from Traveler similar to the one below.  Also show that your system is named appropriately and that you have a named user.

<img width="894" height="792" alt="image" src="https://github.com/user-attachments/assets/fa787ea5-7b48-40a1-a3dc-8c80d62fa500" />

## Wazuh setup

Go to your Wazuh VM

Remove Web01 from the Wazuh Manager

<img width="624" height="645" alt="image" src="https://github.com/user-attachments/assets/8e629de9-b701-48c2-a21f-295045df1e0b" />

On Wazuh run:

`Sudo systemctl restart wazuh-manager`

Switch to NGINX01

run these commands and then `sudo apt install wazuh-agent`

<img width="1270" height="866" alt="image" src="https://github.com/user-attachments/assets/1db00928-09ed-480f-a27a-f13320ce8025" />

Sudo nano /var/ossec/etc/ossec.conf

Change the Address to the IP Address of Wazuh

<img width="1276" height="831" alt="image" src="https://github.com/user-attachments/assets/56d0c831-f164-4888-aad5-5c94688620f2" />

Then run this command

<img width="687" height="136" alt="image" src="https://github.com/user-attachments/assets/bf314c4b-40ff-4a0f-94a4-f8e6421698f7" />

`Sudo systemctl enable wazuh-agent.`

`Sudo systemctl start wazuh-agent.`

<img width="1053" height="65" alt="image" src="https://github.com/user-attachments/assets/aa1ed271-fe97-49e5-8f05-9876af06c449" />

Switch to Wazuh

<img width="576" height="166" alt="image" src="https://github.com/user-attachments/assets/aac1a281-f762-4644-8b03-23940fa130c1" />

Above verifies that nginx is active as an agent of Wazuh

# Deliverable 3.  Screenshot on wazuh that shows an invalid ssh user attempting to login to nginx similar to the one below.

<img width="1280" height="798" alt="image" src="https://github.com/user-attachments/assets/5ab2e304-00c9-4b4d-93a4-f0fb087ce5f2" />

# Deliverable 4.  Screenshot from mgmt01 that shows a ssh session to nginx.

<img width="1281" height="865" alt="image" src="https://github.com/user-attachments/assets/e9566a02-39f3-42f7-b8e1-2a445bdb03ff" />

## DMZ to WAN Drop

Nginx is not allowed to surf the internet.  From nginx, attempt to curl https://champlain.edu

The following test should fail due to firewall restrictions:
nginx->https->champlain.edu

# Deliverable 5.  Provide a screenshot showing a DMZ-to-WAN drop message where the protocol is TCP, DPT=443 and the Destination is the IP presumably associated with champlain.edu

<img width="1918" height="568" alt="image" src="https://github.com/user-attachments/assets/4214bfc7-eef2-4ab7-9696-456fa9b2829a" />

## DHCP Setup

Install a DHCP server on the LAN segment, you can choose your own unused IP in the 172.16.150.0/24 range.  DHCP options should include

Set the Network Device to **LAN**

<img width="396" height="24" alt="image" src="https://github.com/user-attachments/assets/82d82d4e-82a2-49a3-8a43-e8449d8b8b63" />

* an IP range of 172.16.150.100-172.16.150.150
* a router of 172.16.150.2
* a dns server of 172.16.150.2

Type:

`sudo nano /etc/netplan/50-cloud-init.yaml`

<img width="605" height="254" alt="image" src="https://github.com/user-attachments/assets/2765078d-1ae6-430a-a31b-575d29b9a4e9" />

`sudo netplan apply`

**Ping Test**

ping -c 3 172.16.150.2

<img width="610" height="240" alt="image" src="https://github.com/user-attachments/assets/086659d6-d6bb-4cf0-a74a-7ab16e01c812" />

`sudo apt update`

**sudo apt install isc-dhcp-server -y**

<img width="1555" height="855" alt="image" src="https://github.com/user-attachments/assets/98c3a77f-d70c-4d4a-a72a-4187167f4e20" />

**Type:**

`sudo nano /etc/resolv.conf`

<img width="928" height="479" alt="image" src="https://github.com/user-attachments/assets/e8294464-c81d-4fea-bf35-961a3ed50dae" />

**Save it**

Type:

`sudo nano /etc/dhcp/dhcpd.conf`

Scroll all the way to the bottom and type:

<img width="285" height="101" alt="image" src="https://github.com/user-attachments/assets/4a6043fd-0b2b-4c6b-804f-1aade04e6e47" />

* Ctrl + O 

* Ctrl + X

`sudo systemctl restart isc-dhcp-server`

`sudo systemctl status isc-dhcp-server`

<img width="802" height="281" alt="image" src="https://github.com/user-attachments/assets/40fd7ad6-07bb-4c80-a099-d5e712e728cb" />

Go to **wks01**

Go to **IPV4 Properties** and make these changes:

<img width="370" height="426" alt="image" src="https://github.com/user-attachments/assets/67572cdb-ea72-4594-9cae-ce3a10251331" />

# Deliverable 6 Provide a screenshot similar to the one below that shows your DHCP server information similar to the screenshot below.

Go to Command Prompt and type:

`ipconfig /release`

`ipconfig /renew`

`ipconfig /all`

<img width="1610" height="983" alt="image" src="https://github.com/user-attachments/assets/19b042e8-2ace-4b32-aa2d-77fc14ae5417" />

Go back to **dhcp01**

Add the Wazuh GPG key

`curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo apt-key add -`

Add the Wazuh repository

echo "deb https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list

`sudo apt update`

`sudo apt install wazuh-agent -y`

then go to **mgmt01**

Go to your Wazuh Manager

# Deliverable 7.  On wazuh, display an agent based security event for dhcp.  You should repeat the invalid user test you did earlier.

<img width="1209" height="793" alt="image" src="https://github.com/user-attachments/assets/271c3449-b87c-40bf-85f2-c89aee1f0629" />

## Traveler->jump passwordless ssh

# Deliverable 8.  Demonstrate that you can functionally ssh into jump using an RSA keypair.

(WILL FIGURE THIS OUT IN THE FUTURE)

# Deliverable 9.  Demonstrate that wks01 can browse to nginx.  Provide a screenshot similar to the one below.

<img width="860" height="351" alt="image" src="https://github.com/user-attachments/assets/a7f00d3c-4cec-4bc2-9385-8ee505eca9dc" />

# Deliverable 10.  Provide a link to your edge01 configuration on github.  Your firewall will be evaluated for correctness and thoroughness.  Your firewall should be formatted as plaintext using the vyos configuration routine shown below.  This is the only github requirement.

go to **edge01**

type:

show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" | less

NOT:

show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"

<img width="769" height="427" alt="image" src="https://github.com/user-attachments/assets/d244d5a2-eaf7-419e-86e7-a0d14633151b" />

<img width="764" height="426" alt="image" src="https://github.com/user-attachments/assets/dfb2edfa-0f82-4d5f-96a5-00ad63c8d856" />

<img width="766" height="426" alt="image" src="https://github.com/user-attachments/assets/711ae006-3ddc-4717-b55d-e0d80bf5ed2d" />

<img width="766" height="425" alt="image" src="https://github.com/user-attachments/assets/d044933b-c768-4d8d-b29f-ff140099dc35" />

<img width="768" height="253" alt="image" src="https://github.com/user-attachments/assets/13d7e549-6e73-4a4f-870a-06b3509e6aa1" />






















































































































