## Lab 10 || Windows Logging

<img width="624" height="67" alt="image" src="https://github.com/user-attachments/assets/db04ac10-2cca-4813-8ff8-879bd94512b9" />

Bootup **MGMT02** and Login

### Step 1 — Install AD DS Role

Open:

**Server Manager**

<img width="1018" height="749" alt="image" src="https://github.com/user-attachments/assets/f3af56cd-4d57-47fb-9af9-090c87491eb1" />

Click

**Add Roles and Features**

<img width="297" height="57" alt="image" src="https://github.com/user-attachments/assets/389fc12f-b8db-400c-b7e0-b2960f2acec0" />

Go through the wizard:

* **Role-based → Next**
* **Select server → Next**

Check:

**Active Directory Domain Services**

<img width="245" height="15" alt="image" src="https://github.com/user-attachments/assets/807abece-11c3-4f1e-8709-b63ee567a345" />

Click:

**Add Features → Next → Install**

<img width="739" height="561" alt="image" src="https://github.com/user-attachments/assets/2026847c-3e1e-4459-9198-3dcb477ce323" />

### Step 2 — Promote to Domain Controller

After install finishes:

Click:

**Promote this server to a domain controller**

<img width="427" height="203" alt="image" src="https://github.com/user-attachments/assets/32213f4e-94a2-4d2c-abcf-dfe60e2a4145" />

Choose:

**Add a new forest**

Domain name:

**(yourname).local**

<img width="790" height="227" alt="image" src="https://github.com/user-attachments/assets/f902bdd9-909a-49eb-9da5-1c2765bceebb" />

Set:

**DSRM password (WRITE THIS DOWN)**

**Click through defaults → Install**

<img width="884" height="408" alt="image" src="https://github.com/user-attachments/assets/08509e38-5f7a-4e3f-9f76-ab67eeaa85c1" />

The server will reboot

<img width="939" height="692" alt="image" src="https://github.com/user-attachments/assets/6e80df4b-2650-4d23-98a4-2fff8604b429" />






