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





























































