# Step 1: Configure WKS01

First, take a snapshot of the new VM so that if there are any issues,s I can reset

Then configure the Network device and change it to the LAN

<img width="401" height="26" alt="{828E6A96-E126-471A-B459-A7E655E934BF}" src="https://github.com/user-attachments/assets/aaafd830-1cb6-400e-b34b-1258524abe2e" />

**Boot up the VM**

Open Settings

Select Accounts

Select Family & other users

Under Other users, click Add someone else to this PC

Hit next and it should save

Now we add it to the local administrators

<img width="679" height="328" alt="{755E5AD6-4704-4F4E-937E-EDCE2A0AAC1F}" src="https://github.com/user-attachments/assets/87f7dc5f-f68c-4442-b5b9-d8edba54cca2" />

**Changing hostname:**

Open file explorer

Right click “This PC”

Hit “Change settings” where the computer name is

<img width="1027" height="767" alt="{C23578B5-801C-46A2-B9D3-94D9B71DE7E7}" src="https://github.com/user-attachments/assets/d785cf7e-0f9c-4e4a-868b-ce501009628e" />

Hit ok after setting your hostname

PC should show this pop up

<img width="349" height="186" alt="{D98EFC9E-8F49-42E7-B6DA-C91F6CE73B02}" src="https://github.com/user-attachments/assets/e7e89dc0-d30f-46bb-a060-ca6a552ea48e" />

**Getting wks01 on to the network**

Type control panel in the search bar right next to the windows button

Click on Network and Internet

Click Network and Sharing Center

Click change adapter settings

Right click on the Ethernet connection

Properties

IPv4

<img width="360" height="470" alt="{D8986A40-0FE3-45CE-AF74-09F4BEEAE8D3}" src="https://github.com/user-attachments/assets/dacdb51c-8e1a-40a9-9e34-d7a8b7ed007b" />

**Enter the following information**

<img width="399" height="455" alt="{2B673A3D-EED1-430A-BF57-8AAC18A62264}" src="https://github.com/user-attachments/assets/46ae72c6-4379-465d-8116-821d353b53c3" />

# Then switch to FW01

<img width="720" height="396" alt="{5220FADB-1D3F-45D9-871F-B6C185567DCE}" src="https://github.com/user-attachments/assets/3dd10299-3fb7-4826-ba4b-f1172003b23e" />

Switch back to Wks01

# Deliverable 1:  Validate LAN access (you will test MGMT later) Provide a screenshot similar (change the IP address) to the one below.  From WKS01:

<img width="528" height="512" alt="{A492003F-81FB-4E5F-8740-657FB5C2DF01}" src="https://github.com/user-attachments/assets/f69fbafc-4078-4f55-b790-f2a49ecc5bfb" />

# Deliverable 2:  You should also be able to get to your DMZ based web server from WKS01.  Provide a screenshot from WKS01 similar to the one below:

<img width="987" height="701" alt="{1943FEF9-B9FC-4684-BE8A-A40788C094B8}" src="https://github.com/user-attachments/assets/ecb0cd73-0291-4e5c-a831-f3c5acf38565" />

# Step 3: Configure fw-mgmt

**Get a snapshot**

Then set up the Network device with the first one being LAN and the second one being MGMT

<img width="1430" height="51" alt="{1722C1C5-260B-4FBD-88E7-8680626B892C}" src="https://github.com/user-attachments/assets/9a0a7ca0-9682-41d1-bc5a-9f1d61c677f4" />

Boot it up

Setting up the hostname

Removing DHCP interfaces

<img width="722" height="254" alt="{956243DD-F05C-47B5-A286-D6BE4C4F0633}" src="https://github.com/user-attachments/assets/04c52aa0-7b0d-4d58-90fc-9d363f544ec5" />

It was empty to begin with…

Setting the Interfaces

<img width="726" height="319" alt="{64345B7C-32E0-4614-B39A-7B2B9EAB5BAF}" src="https://github.com/user-attachments/assets/3a4e26a0-9e4f-496d-ba4c-2e21fe364938" />

Then set the IP address for the given Interfaces

<img width="729" height="309" alt="{630B0183-B378-4C4C-A6C6-047019A3B107}" src="https://github.com/user-attachments/assets/a0078dd4-e3e2-4d4a-82eb-28bfba99b2bd" />

Setting the route

<img width="723" height="297" alt="{BB47D405-FB08-488B-98A7-D0A38CD06923}" src="https://github.com/user-attachments/assets/c580a04f-d125-4af5-b2e3-db1b7e793449" />

DNS Forwarding

<img width="722" height="375" alt="{675602D8-514D-456B-812D-666E04DDC618}" src="https://github.com/user-attachments/assets/7e8d9eb6-0c4f-448c-b875-789c9b3fb28e" />

# Now switch to MGMT02

**Create a snapshot**

For the network device change it to the MGMT option

<img width="627" height="283" alt="{31036837-4F16-4F06-A5B0-2C7F3639D02F}" src="https://github.com/user-attachments/assets/bf41120b-9d13-402b-8e8e-b523aa277d81" />

**Then Boot them UP**

Repeat the exact same steps I did for the WKS01 but make sure you configure the Interface differently since it will be using a different IP.

**MGMT02 IP configuration:**

<img width="400" height="452" alt="{E0802C02-FC32-453E-9722-7B1F1F072C8E}" src="https://github.com/user-attachments/assets/5b223d5e-6ba4-4ca5-9aee-ca8d25321ab3" />

Changing hostname:

Open file explorer

Right click “This PC”

Hit “Change settings” where the computer name is

<img width="868" height="691" alt="{8CFEE5ED-AFCD-4B1A-928B-8C580FC73475}" src="https://github.com/user-attachments/assets/23a283c7-669a-46c5-9798-7b43fa8f4582" />

Hit change

<img width="323" height="386" alt="{05F8000B-884A-459C-914D-CB520AD0C9B5}" src="https://github.com/user-attachments/assets/eeda979f-5772-4b07-8edb-637e7c91b6cb" />

Hit ok after setting your hostname

**Get Mgmt02 on the network**

Type control panel in the search bar right next to the windows button

Click on Network and Internet

Click Network and Sharing Center

Click change adapter settings

Right click on the Ethernet connection

<img width="255" height="104" alt="{CA414B21-6732-4F0E-B859-B507DAA18BB8}" src="https://github.com/user-attachments/assets/9786c63f-310e-42ce-8412-8f7c7f0ee3a1" />

Properties

IPv4

<img width="362" height="468" alt="{FED6A124-9799-4D8C-96F3-06A8E48868C9}" src="https://github.com/user-attachments/assets/1fcca6ae-0523-4aa9-a053-40d4f1d109d4" />

Enter the following information

<img width="397" height="454" alt="{7D55AE9B-9936-4F5B-9F77-0DC30FA133E6}" src="https://github.com/user-attachments/assets/644c8b5d-e5fa-4538-a4c0-07bd044fb611" />

# Switch to FW01

<img width="724" height="407" alt="{2B303048-C9C8-4B2E-88E0-C9408285117B}" src="https://github.com/user-attachments/assets/4b7cc381-1a3c-4741-b61b-7be9f632f4da" />

# Switch to fw-mgmt

<img width="724" height="410" alt="{D4EAC782-B936-448C-9305-55A2C3B1CFD2}" src="https://github.com/user-attachments/assets/f5467f37-e068-4748-a549-9accb500f722" />

**Switch to mgmt02**

# Deliverable 3.  On mgmt02, provide a screenshot similar to the following one 































