# Final Assessment

General Instructions - **Read First**

* Open internet, open notes, but no open neighbor nor remote support. You are ON YOUR OWN for this submission, so no communications with others during the assessment.

* Make sure you follow the submission guidelines.

* Most of your infrastructure’s configuration is going to be rather familiar: it is still vyos, linux and windows. For the rest, you research and deploy the delta indicated below. 

**Scenario:** You are interviewing for a solid position, and you have passed the first round. The next round is the technical portion, where you have been given two weeks to complete & upload a recorded demonstration instead of submitting a written submission with screenshots. In order to demonstrate your proficiency, the approximate 15-20-minute recorded demo should present your infrastructure as a client tour, where you illustrate and prove relevant configurations mentioned below. Good luck!

# Hints - Read Second

Same Hosts using the same IPs:

* traveler
* [edge01](https://docs.vyos.io/en/latest/)
* nginx
* jump
* wks01
* [fw-mgmt](https://docs.vyos.io/en/latest/)
* mgmt01
* [mgmt02](https://learn.microsoft.com/en-us/windows-server/)
* [wazuh](https://documentation.wazuh.com/current/index.html)

**Network Schema:**

* Use the same hosts + IP setup within the same segmented zones
* FW Interfaces, Zones and Rules must have related descriptions
* ICMP via WAN => EDGE01: Do not allow
* You may choose to allow or disallow between the other internal zones

**Jump**

* Create a named guest jump account, and a named admin jump account
* Evidence of the default guest account being locked down
* Passwordless SSH from traveler to named guest jump account using cert from CA
* Passwordless SSH from a MGMT VM to a named jump admin account using a cert from CA

**Firewalls**

* Set system hostname to “edge01” and “fw-mgmt” accordingly
* Create named local power users with password, to be used for configs going forward
* Regular system configs, zones and rules
* DNAT rules so that traveler01 can access nginx and jump without showing its true IP

**MGMT02**

* Promote to a DC 
* Configs via domain named power-adm account 
* Name resolution for every host except traveller, to be used going forward instead of internal IPs
* Config and deploy certs via CA role, to be used for Passwordless SSH and HTTPS

**Wazuh**

* All hosts on DMZ, LAN, and MGMT forward logs to Wazuh
* Select a [MITRE](https://attack.mitre.org/) attack technique to deploy and identify in Wazuh logs for threat hunting
* Prefer it not be elaborate nor grand in scale nor complexity, just to make sure Wazuh picks it up

**Nginx01**

* Basic website
* Deploy and test a WAF
* Not allowed to surf the internet
* HTTPS using cert via CA on MGMT02

**WKS**

* Join ADDS domain
* Name resolution for every hosts except traveller
* Confirm successful HTTPS via NGINX

## Edge01 Setup

Set the Networks as follows:

<img width="827" height="77" alt="image" src="https://github.com/user-attachments/assets/b80e84b2-7263-41b8-a9be-7f5034383425" />

Boot up Edg01

Login as normal

<img width="832" height="232" alt="image" src="https://github.com/user-attachments/assets/06c85bb4-d862-463e-ab51-45aca9482710" />

First thing to do is set up the hostname

<img width="720" height="251" alt="image" src="https://github.com/user-attachments/assets/2bdac924-0c16-4cee-a197-10c1d224ffeb" />

Run the reboot command to apply the new hostname and commands you ran

Username should now be **edge01-joseph**

<img width="735" height="266" alt="image" src="https://github.com/user-attachments/assets/68dd11c3-8c3c-4a18-b252-3041a0b6065d" />

Now, let's set up the interfaces

<img width="1275" height="523" alt="image" src="https://github.com/user-attachments/assets/1151d8c1-1290-498b-b3dd-548801458588" />

Now, set up routing

<img width="1278" height="307" alt="image" src="https://github.com/user-attachments/assets/c8e5e5a6-021c-4248-8018-63ae81030384" />

Now, let's set up DNS Forwarding

<img width="1277" height="638" alt="image" src="https://github.com/user-attachments/assets/4e17508a-6de9-429e-8a7e-71a6de8840ac" />

Now we will set up SSH

<img width="1151" height="203" alt="image" src="https://github.com/user-attachments/assets/cb53ac20-12f1-41e5-beb9-bd8a95bab5a1" />

Now we will do the Firewall rules

**DMZ -> LAN**

<img width="720" height="357" alt="image" src="https://github.com/user-attachments/assets/5b40100a-157a-4ca7-ba75-52f2fd5ae658" />

**DMZ -> WAN**

<img width="1279" height="430" alt="image" src="https://github.com/user-attachments/assets/ee00f44d-c2a2-4dc8-a090-aeb28f221f23" />

**LAN -> DMZ**

<img width="1273" height="540" alt="image" src="https://github.com/user-attachments/assets/9a702349-5595-4de5-8902-87a57a2c1f87" />

<img width="1280" height="397" alt="image" src="https://github.com/user-attachments/assets/897db843-f3e1-4489-b053-1ad41c8b5edb" />

**LAN -> WAN**

<img width="1246" height="151" alt="image" src="https://github.com/user-attachments/assets/78d8274e-db3d-4074-9fb6-d4c1eff95ec3" />

**WAN -> DMZ**

<img width="1280" height="629" alt="image" src="https://github.com/user-attachments/assets/637f5e03-cc6d-4d8f-a756-19d394d3ed09" />

<img width="1275" height="438" alt="image" src="https://github.com/user-attachments/assets/0f932a7f-e54c-4486-8d99-80b6fc69392e" />

**WAN -> LAN**

<img width="1276" height="396" alt="image" src="https://github.com/user-attachments/assets/7131980c-a88d-4fad-83c1-067d8441c656" />

**Setting up NAT rules**

<img width="1280" height="639" alt="image" src="https://github.com/user-attachments/assets/a599189e-8628-456a-8fed-6ae758d11461" />

<img width="1279" height="320" alt="image" src="https://github.com/user-attachments/assets/986eca12-8a31-4646-9aef-b21f4f422b2e" />

<img width="1281" height="606" alt="image" src="https://github.com/user-attachments/assets/4c9b951e-c2c7-423a-bf99-55bd0843ff9a" />

* `Commit`
* `Save`
* `Exit`

**Setting up Zone policies**

<img width="1278" height="706" alt="image" src="https://github.com/user-attachments/assets/8ec3f07d-d3f8-4732-891d-4c01b7d362ee" />

**Forgot to include this**

<img width="1281" height="337" alt="image" src="https://github.com/user-attachments/assets/afe09f3b-e195-4bee-8b95-cab2bcf207fb" />

**Create a local “power user” account**

<img width="1280" height="62" alt="image" src="https://github.com/user-attachments/assets/3cd89e17-3389-4afe-a08e-7e02d05551e9" />

* `Commit`
* `Save`
* `Exit`

**Verify it worked**

`show configuration commands | match login`

<img width="1290" height="288" alt="image" src="https://github.com/user-attachments/assets/2f4eb87a-ec2a-41af-981d-d990088f0654" />

**Login to the new user you created **

<img width="1278" height="612" alt="image" src="https://github.com/user-attachments/assets/60ca9cac-53de-45be-9c1d-b69a304bf8ab" />

**For now, edge01 is all set up...**

## Nginx01 Setup

Set the Networks as follows:

<img width="396" height="26" alt="image" src="https://github.com/user-attachments/assets/257b2b2e-b5c1-47cb-b8c5-1f173e0d800f" />

Boot up Nginx01 and log in

<img width="508" height="160" alt="image" src="https://github.com/user-attachments/assets/d3f28be6-c253-4018-acca-b6cf9847deea" />

Add a new user

<img width="445" height="211" alt="image" src="https://github.com/user-attachments/assets/faf1cff4-26c0-4bc2-9ae8-604c864c785f" />

Set the hostname

`sudo hostnamectl set-hostname nginx01-(yourname)`

Lets setup the network

`cd /etc/netplan`

<img width="573" height="29" alt="image" src="https://github.com/user-attachments/assets/36538eaf-a546-4409-90b3-4601530167ac" />

`sudo nano 50-cloud-init.yaml`

<img width="762" height="348" alt="image" src="https://github.com/user-attachments/assets/a2869cd4-f8e1-4f41-8dff-e3cc70a52c71" />

`sudo netplan apply`

<img width="877" height="249" alt="image" src="https://github.com/user-attachments/assets/966b3523-e928-414c-b6cb-15f6b2a82041" />

ping the internal network

<img width="553" height="196" alt="image" src="https://github.com/user-attachments/assets/f9a59670-01d4-47d5-850d-a9ea14cf5172" />

Make sure nginx can't ping outside its network

<img width="644" height="255" alt="image" src="https://github.com/user-attachments/assets/d3ff94ac-1cf5-4240-bdb0-6dbf959f95a9" />

Good!


























































































