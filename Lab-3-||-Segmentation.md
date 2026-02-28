## Deliverable 1:  Validate LAN access (you will test MGMT later) Provide a screenshot similar (change the IP address) to the one below.  From WKS01:

<img width="605" height="607" alt="image" src="https://github.com/user-attachments/assets/7299a745-6122-45cb-add6-bc83c6a1b391" />

## Deliverable 2:  You should also be able to get to your DMZ based web server from WKS01.  Provide a screenshot from WKS01 similar to the one below:

<img width="988" height="700" alt="image" src="https://github.com/user-attachments/assets/07fa7614-33dc-4466-b77d-f582701031af" />

# Step 3: Configure fw-mgmt

**Get a snapshot**

Then set up the Network device with the first one being LAN and the second one being MGMT

<img width="612" height="51" alt="image" src="https://github.com/user-attachments/assets/2de9ebf0-1fa2-407a-9291-5b6a3fa4dd9a" />

Boot it up

Setting up the hostname

<img width="279" height="36" alt="image" src="https://github.com/user-attachments/assets/d04c0c0c-47b3-4f2c-8f24-55b04ea2c16c" />

**Removing DHCP interfaces**

<img width="624" height="205" alt="image" src="https://github.com/user-attachments/assets/1dae29ec-7e8c-476c-8526-f4af85935a77" />

It was empty to begin with…

Setting the Interfaces

<img width="479" height="116" alt="image" src="https://github.com/user-attachments/assets/49c264f7-7604-43fe-9501-f24886d2e3a5" />

Then set the IP address for the given Interfaces

<img width="721" height="303" alt="image" src="https://github.com/user-attachments/assets/80b25b42-f054-4b1b-9556-e8291f193661" />

Setting the route

<img width="720" height="272" alt="image" src="https://github.com/user-attachments/assets/ab5f0176-b5cb-4a2d-98e4-6c34abaa6fac" />

DNS Forwarding

<img width="719" height="370" alt="image" src="https://github.com/user-attachments/assets/c409a216-fd10-437b-aa0c-1d0291d2d01b" />

# Step 4: Configure mgmt02

**Create a snapshot**

For the network device change it to the MGMT option

<img width="827" height="23" alt="image" src="https://github.com/user-attachments/assets/b2bf8e5f-ef16-4efc-8d5e-145b7b05ed2a" />

Then Boot them UP

Repeat the exact same steps I did for the WKS01 but make sure you configure the Interface differently since it will be using a different IP.

MGMT02 IP configuration:

<img width="399" height="455" alt="image" src="https://github.com/user-attachments/assets/dccf2247-f6e3-4c59-a179-ec57a590b591" />

# Switch to mgmt02

## Deliverable 3.  On mgmt02, provide a screenshot similar to the following one

<img width="406" height="241" alt="image" src="https://github.com/user-attachments/assets/7eba1de4-1e87-4356-8158-4a5c1d121b54" />

# Step 6: Shutdown log01

Say goodbye to your syslog server! If you are done with previous labs, feel free to turn it off. It will be removed in a few days. We are going to configure a new box called wazuh that will eventually capture security relevant logs from configured systems.

# Step 7: Configure server Wazuh

Wazuh is a new ubuntu server. Configure it on the ****SEC350-MGMT**** network with the following address information. It may take some time to boot because it's looking for a non-existent dhcp server.

****Now we will setup Wazuh:****

****Add Wazuh to the MGMT network, Then take a snapshot and then boot up Wazuh****

<img width="398" height="204" alt="image" src="https://github.com/user-attachments/assets/707c857d-7a8c-4407-b04b-902a747f90fa" />

Sign into Wazuh:

****(Username: Champuser)****

****(Password: Ch@mpl@1n!25)****

****Made a new account****

<img width="703" height="345" alt="image" src="https://github.com/user-attachments/assets/43c5b253-553e-46f0-bbc6-fcf5956063ea" />

<img width="425" height="38" alt="image" src="https://github.com/user-attachments/assets/fc2fa781-787f-4e60-adc3-6185ed255040" />

**Configure your Wazuh interface:**

<img width="479" height="21" alt="image" src="https://github.com/user-attachments/assets/7913f043-87e8-4d57-9990-9772dfff933e" />

I deleted some text and then added this

<img width="431" height="234" alt="image" src="https://github.com/user-attachments/assets/37d9f538-d988-4b98-8303-5764cc85a644" />

Save your script

**Then change the hostname**

<img width="470" height="75" alt="image" src="https://github.com/user-attachments/assets/9a3e506d-a521-4ae9-a5fe-fd9aeafad8d3" />

**Reboot**

**Sign in as your new user**

I have already done this before setting up the hostname

## Deliverable 4.  On Wazuh, provide a screenshot similar to the one below that shows your correct hostname, named administrative (sudo) user logged in, and able to ping google.com and curl your web server.

<img width="821" height="488" alt="image" src="https://github.com/user-attachments/assets/fd33f683-3de0-4090-9e0b-792474f317a5" />

<img width="687" height="266" alt="image" src="https://github.com/user-attachments/assets/221cd87f-d645-456f-86f7-0ca83a44066d" />

### Switch to web01

<img width="426" height="133" alt="image" src="https://github.com/user-attachments/assets/fbfa51a4-81a4-47c8-adc6-14cf59922ebd" />

### Switch to fw01

<img width="558" height="221" alt="image" src="https://github.com/user-attachments/assets/ef905021-3ac5-4889-bdab-0340899f2567" />

### Switch to MGMT01

## Deliverable 5. On mgmt1, provide a screenshot similar to the one below showing:

* ssh from mgmt1 on LAN to wazuh on MGMT

* another ping to Google

* traceroute to champlain.edu with 4 hops

<img width="802" height="573" alt="image" src="https://github.com/user-attachments/assets/1e57ca35-0311-4fc7-bb2e-a873750ba206" />

## Deliverable 6. A screenshot similar to the one below that shows a ping from web01 to wazuh.

<img width="552" height="214" alt="image" src="https://github.com/user-attachments/assets/7b652cd9-eff6-4926-9f46-5448811a942b" />

## Deliverable 7.  Export the firewall configurations at the end of Module 03 for fw-mgmt and fw1.  The following command line will provide the most usable format.  Provide screenshots or links to your firewall configurations in github.

**fw-mgmt:**

`show configuration commands | grep -v "syslog\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > fw-mgmt-config.txt`

<img width="935" height="607" alt="image" src="https://github.com/user-attachments/assets/2e005a76-ec68-478a-a6b4-8329a0e35767" />

**fw1-joseph:**

`show configuration commands | grep -v "syslog\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > fw1-config.txt`

<img width="934" height="686" alt="image" src="https://github.com/user-attachments/assets/c31ee8b6-0943-4504-ba33-c4e6288a44ff" />

## Deliverable 8.  Update your network diagram and add it to your github. Provide a link.

<img width="950" height="717" alt="image" src="https://github.com/user-attachments/assets/d6043f70-ede3-4125-81a0-273fb29718e8" />


















































