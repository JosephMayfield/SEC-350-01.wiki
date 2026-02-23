# Deliverable 1:  Validate LAN access (you will test MGMT later) Provide a screenshot similar (change the IP address) to the one below.  From WKS01:

<img width="605" height="607" alt="image" src="https://github.com/user-attachments/assets/7299a745-6122-45cb-add6-bc83c6a1b391" />

# Deliverable 2:  You should also be able to get to your DMZ based web server from WKS01.  Provide a screenshot from WKS01 similar to the one below:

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












