## Intorduction

<img width="625" height="118" alt="image" src="https://github.com/user-attachments/assets/c72a28f0-fe50-42f6-b3a2-2a84a6aa1004" />

## Installation

For a single-node installation on [wazuh](https://documentation.wazuh.com/current/quickstart.html), run the following command on your Wazuh server.

`curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`

<img width="1135" height="203" alt="image" src="https://github.com/user-attachments/assets/ac9cc57a-08d0-460a-b79d-419a20622d76" />

This is gonna take a bit

**REMEMBER THIS**

<img width="396" height="38" alt="image" src="https://github.com/user-attachments/assets/5c29cdb0-50fc-4384-a22e-da89ba92ccb5" />

Type this in Chrome:

`https://172.16.200.10`

Click advanced:

<img width="1208" height="770" alt="image" src="https://github.com/user-attachments/assets/3a63519e-a15e-452a-a14c-740467e38f53" />

Go here: 

<img width="1201" height="602" alt="image" src="https://github.com/user-attachments/assets/83416fc5-e59b-4a2e-92e8-d03adb3d29b0" />

Add new group:

Name it **linux**:

**Deliverable 1. A screenshot that clearly shows your wazuh server as accessed via mgmt01 similar to the one below**

<img width="1212" height="423" alt="image" src="https://github.com/user-attachments/assets/235af5be-2cbf-412a-972d-5ad21874e93b" />

Go back to Cmd:

**ssh into web01**

### Add the Wazuh repo

`sudo rpm --import https://packages.wazuh.com/key/GPG-KEY-WAZUH`

`sudo tee /etc/yum.repos.d/wazuh.repo <<EOF`

<img width="470" height="164" alt="image" src="https://github.com/user-attachments/assets/b25cbc9a-81d7-4c30-a003-974d3c22ed30" />

### Install Agent (Correct Way)

sudo WAZUH_MANAGER='172.16.200.10' yum install wazuh-agent -y

<img width="1149" height="597" alt="image" src="https://github.com/user-attachments/assets/9b0b2267-bf80-4284-916a-8ad84ebbcad3" />

### Start and Enable

`sudo systemctl daemon-reload`

<img width="517" height="37" alt="image" src="https://github.com/user-attachments/assets/e25cfb9f-7e62-4890-bfbd-99388de17948" />

`sudo systemctl enable wazuh-agent`

<img width="1137" height="54" alt="image" src="https://github.com/user-attachments/assets/46a811b7-4082-4156-bb9c-808c3484e3dc" />

`sudo systemctl start wazuh-agent`

<img width="528" height="39" alt="image" src="https://github.com/user-attachments/assets/90cf163f-ed15-408c-af8b-33b64434dbe7" />

## Verify

`sudo systemctl status wazuh-agent`

You want to see:

`active (running)`

<img width="1197" height="616" alt="image" src="https://github.com/user-attachments/assets/ed077e02-0340-4951-b8e6-3ccdb4ef073e" />

**Deliverable 2. Provide a wazuh screenshot that shows the registered agent on web01**

<img width="1207" height="722" alt="image" src="https://github.com/user-attachments/assets/32445f69-c512-4e8b-b01a-653924ffe728" />

**Deliverable 3. Attempt an ssh login using an invalid user on web01 similar to the screenshot below. Search web01's wazuh security events until you find the associated event.**

Go back to CMD:

<img width="913" height="206" alt="image" src="https://github.com/user-attachments/assets/eafa4d8f-0027-4373-b5c6-e0b4f8acbfcf" />

Go back to Wazuh in Chrome: 

<img width="981" height="556" alt="image" src="https://github.com/user-attachments/assets/4a7cba5b-b30b-4e49-bad5-8ee61976595e" />

























