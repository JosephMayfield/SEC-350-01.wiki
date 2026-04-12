## Lab 10 || Windows Logging

<img width="624" height="67" alt="image" src="https://github.com/user-attachments/assets/db04ac10-2cca-4813-8ff8-879bd94512b9" />

Bootup **MGMT02** and Login

### Step 1 — INSTALL AD + DNS

Open:

**Server Manager**

<img width="1018" height="749" alt="image" src="https://github.com/user-attachments/assets/f3af56cd-4d57-47fb-9af9-090c87491eb1" />

Click

**Add Roles and Features**

<img width="238" height="27" alt="image" src="https://github.com/user-attachments/assets/11fc98ad-fd60-45e7-8b16-5023fe6af7bd" />

* Active Directory Domain Services

* DNS Server (CRITICAL)

* Group Policy Management

<img width="545" height="224" alt="image" src="https://github.com/user-attachments/assets/f9cbed45-74a2-4591-8ddf-3403d687e579" />

<img width="546" height="28" alt="image" src="https://github.com/user-attachments/assets/02ae572c-9167-46de-9190-ba1017569ac3" />

Click:

**Next → Install**

<img width="580" height="327" alt="image" src="https://github.com/user-attachments/assets/8e1565da-ecae-4d99-9208-024369934f33" />

Click:

**Promote this server to a domain controller**

<img width="355" height="158" alt="image" src="https://github.com/user-attachments/assets/600c8e57-022f-40f8-915d-a4c612b6b7bf" />

Choose:

**Add a new forest**

Domain:

**(yourdomain.local)**

<img width="495" height="173" alt="image" src="https://github.com/user-attachments/assets/f40c089c-5d8b-455e-8adc-7485566257c4" />

Set:

DSRM password

**Click through defaults → Install → Reboot**

<img width="755" height="461" alt="image" src="https://github.com/user-attachments/assets/5feadaf3-c24b-4323-b9d8-6946edc75f57" />


### Step 2 - FIX NETWORK PROFILE (VERY IMPORTANT)

VM: **MGMT02**

<img width="390" height="414" alt="image" src="https://github.com/user-attachments/assets/2ed31d3f-5b9d-4ddc-aadb-e5a01a5528a9" />

Make sure that this is set right, then ping both DNS

* `ping 172.16.200.2`

* `ping 127.0.0.1`

<img width="526" height="509" alt="image" src="https://github.com/user-attachments/assets/19400e34-cdef-4c51-999c-5e14b331ee45" />

### Step 3 - CONFIGURE FIREWALL (MGMT FIREWALL ONLY)

VM: **FWMGMT**

**LAN_to_MGMT**

[LAN_to_MGMT](https://github.com/JosephMayfield/SEC-350-01/blob/main/LAN_to_MGMT)

`Commit`

`Save`

**MGMT_to_LAN**

`Commit`

`Save`

[MGMT_to_LAN](https://github.com/JosephMayfield/SEC-350-01/blob/main/MGMT_to_LAN)

Once you added all these ports you can check to ensure that wks01 can see using powershell: Test-NetConnection 172.16.200.11 -Port 53 or bash nc -zv 172.16.200.11 53

<img width="577" height="189" alt="image" src="https://github.com/user-attachments/assets/9ee5919f-01d3-47f8-a449-90f1a6740a83" />

### Step 4 - Join wks1 to Domain

VM: **WKS01**

Apply This to DNS

<img width="498" height="567" alt="image" src="https://github.com/user-attachments/assets/fa8e92bc-a299-4df7-8dc2-cd9ca7a30bde" />

Click OK

Go back to Control Panel

<img width="952" height="477" alt="image" src="https://github.com/user-attachments/assets/a5f4877c-ca5e-4b32-bc90-f540a28e22b7" />

Go to System and Security

<img width="371" height="125" alt="image" src="https://github.com/user-attachments/assets/5e11db98-5d3f-4eeb-a7d5-76fc77dc7169" />

Go to System 

<img width="543" height="74" alt="image" src="https://github.com/user-attachments/assets/d0a76a49-d46c-4ba9-87da-a3435147dc03" />

Go to Here:

<img width="710" height="185" alt="image" src="https://github.com/user-attachments/assets/639b67fe-a88b-4716-8d58-90e5b283c1dc" />

Go to change settings

Click Change

<img width="513" height="584" alt="image" src="https://github.com/user-attachments/assets/afec7d93-cf48-4dfb-92f6-a1cf801d9173" />

put in (yourname.local)

<img width="399" height="483" alt="image" src="https://github.com/user-attachments/assets/317f7bc8-7ce5-41c1-a2dc-d07703470d2b" />

Click OK

<img width="567" height="369" alt="image" src="https://github.com/user-attachments/assets/90ee4b34-44f4-4834-9d5d-a26d8cb74f65" />

Add **Domain Admin** of **MGMT02** and Password

<img width="351" height="188" alt="image" src="https://github.com/user-attachments/assets/e6e52108-1a2d-4b39-858e-a39bb348e555" />

Success!

<img width="351" height="188" alt="image" src="https://github.com/user-attachments/assets/de73863c-9a60-47ab-8918-905c329bd22f" />

It will prompt to restart

<img width="438" height="230" alt="image" src="https://github.com/user-attachments/assets/96132007-4873-49d5-8987-62ad770ebc58" />

Login via your **MGMT02 Domain Admin User**

`whoami`

`ipconfig /all`

## Deliverable 1.  Install Active Directory Domain Services on mgmt02. Join wks1 to your new domain. Provide a screenshot showing a whoami and an ipconfig /all on wsk1 that indicates you are logged in as a domain user-adm account.

<img width="1278" height="978" alt="image" src="https://github.com/user-attachments/assets/0af3d899-6421-448a-996f-4c04140682fb" />

### Step 5 - Install Wazuh Agent

VM: **WKS01**

Run this in **Powershell**

Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows' 

**(Remove the \q in the command, for some odd reason, it will now output what commands are supposed to do)**

Click **I Accept the terms in the License Agreement**

<img width="612" height="479" alt="image" src="https://github.com/user-attachments/assets/154f0273-f1bd-428d-9dd6-691c5398863d" />

**Install**

<img width="563" height="410" alt="image" src="https://github.com/user-attachments/assets/c94f51f7-d445-41b2-a2c4-9a6608cdde89" />

Click Yes

<img width="617" height="478" alt="image" src="https://github.com/user-attachments/assets/befb9e1e-4335-45c0-97cf-f0d53299a694" />

Save it via this command

<img width="1050" height="88" alt="image" src="https://github.com/user-attachments/assets/e1b2894f-75e7-43f0-a44c-dccd2e1da018" />

Run the Agent configuration interface

`NET START WazuhSvc`

<img width="565" height="222" alt="image" src="https://github.com/user-attachments/assets/46626cdb-534b-40a5-855b-3525430b9d2a" />

**Finish**

WK: WKS01

* Open RDP
* In the RDP login screen, click Show Options
* Go to the Local Resources tab
* Click More under Local devices and resources
* Expand Drives and check your C: drive
* Then connect to mgmt02

Go to your file explorer while your are rdped into mgmt02

<img width="387" height="121" alt="image" src="https://github.com/user-attachments/assets/b5fa1295-fd07-4d3a-a650-7dbbd112bed0" />

Click on what the image shows above

This allows us to drag-and-drop the file over to mgmt02.

Then we can run this modified command:

<img width="1049" height="58" alt="image" src="https://github.com/user-attachments/assets/c76fcf4e-e20e-4a0b-a1f8-82534864c840" />

**Install**

<img width="613" height="474" alt="image" src="https://github.com/user-attachments/assets/f77cca04-d209-46b6-bb06-362afb5d0879" />

Run the **Agent Configuration Interface**

<img width="609" height="477" alt="image" src="https://github.com/user-attachments/assets/4020baaa-21fb-43ba-b8a0-4e85c08cd0e5" />

**Finish**

<img width="396" height="347" alt="image" src="https://github.com/user-attachments/assets/435f5f95-a9d6-45fd-bd8e-467059dfcbfd" />

**Save**

<img width="392" height="102" alt="image" src="https://github.com/user-attachments/assets/4c40e85b-7581-45fd-869e-1cb664035736" />

## Deliverable 2.  Figure out how to install Wazuh agents on wks1 and mgmt02, remembering MGMT does not enjoy the same internet connectivity as LAN.  Provide a screenshot similar to the one below that shows these agents are registered with Wazuh.  Make sure to create a new Agent. 

<img width="1272" height="855" alt="image" src="https://github.com/user-attachments/assets/7291afef-918c-4c04-98b6-00e2d531699d" />

**Conduct the following tests.  For each test, identify the event within Wazuh, providing a screenshot of the associated raw event:**

## Deliverable 3.  Login to a regular domain user account yourname@yourdomain on wks1. This should be a successfully valid connection.  You should be able find the workstation login event within the events for the wks1 agent.

<img width="1432" height="515" alt="image" src="https://github.com/user-attachments/assets/56f059fc-9bd4-40f1-929a-83eaa184a761" />

## Deliverable 4.  Login to a junk account ‘eviluser@yourdomain’ on wks1.  This should fail. Find the event where data.win.eventdata.targetUserName=eviluser

<img width="1456" height="753" alt="image" src="https://github.com/user-attachments/assets/3009408e-0efa-460d-bbac-d2e73f169e0b" />

## Deliverable 5.  RDP from wks1 to mgmt02 using your valid domain user-adm credentials.  Find the event that shows that connection.


<img width="1184" height="305" alt="image" src="https://github.com/user-attachments/assets/2c6b1ee8-be50-4726-892c-9e200f2ed93e" />


## Deliverable 6.  Do the RDP test again, but use incorrect credentials.  Make sure to show that this was a remote login. Include the source address or hostname.

<img width="1198" height="271" alt="image" src="https://github.com/user-attachments/assets/5435ba53-86af-4406-918a-42bb3e9ba059" />

## Deliverable 7.  Provide a link to a technical journal entry that describes 
* the changes required to your firewall or your dhcp server to allow wks1 to become a member of your domain.
* any issues you overcame like getting the wazuh agent installer copied over to mgmt02

In this lab, I successfully joined wks1 to the joseph.local Active Directory domain hosted on mgmt02 by configuring proper DNS and firewall settings across segmented networks.

The most important requirement was setting the DNS on wks1 to point to the domain controller (172.16.200.11). Without correct DNS, the workstation could not locate the domain controller or resolve necessary SRV records for authentication.

On the MGMT firewall (VyOS), I configured rules to allow Active Directory traffic between the LAN (172.16.150.0/24) and MGMT (172.16.200.0/28) networks. This included allowing ports for DNS, Kerberos, LDAP, SMB, RPC, and dynamic RPC ranges. I used port-groups (AD-TCP and AD-UDP) to simplify rule management and applied them in both directions (LAN-to-MGMT and MGMT-to-LAN).

A major issue I encountered was that firewall rules were initially created but not applied to the interfaces. This prevented any communication between networks. Once I applied the rules to the correct interfaces, connectivity was restored and the domain join succeeded.

Additional issues included DNS misconfiguration and missing SRV record resolution, which were resolved by restarting Netlogon and re-registering DNS on mgmt02. I also corrected an incorrect DNS suffix that was interfering with domain resolution.

After resolving these issues, I successfully:

* Joined wks1 to the domain
* Logged in with a domain user
* Performed RDP from wks1 to mgmt02
* Verified both successful (Event ID 4624) and failed (Event ID 4625) login events in Wazuh

Overall, this lab demonstrated the importance of proper DNS configuration, firewall rule application, and network connectivity when working with Active Directory in a segmented environment.





































































