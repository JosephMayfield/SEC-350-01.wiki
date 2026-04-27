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

Boot up and Login

**First thing to do is setup hostname**

<img width="600" height="299" alt="{38713DF1-39DE-4370-97CF-6305E209B193}" src="https://github.com/user-attachments/assets/6d87b05d-f5ce-4e4c-adac-f4da1b758333" />

Username should now be edge01-joseph

<img width="951" height="204" alt="{DB262584-3BA4-4940-BD6E-0FE5FD89611C}" src="https://github.com/user-attachments/assets/be4b81c3-4f83-46aa-977f-ee2a491c52d3" />

**Now, let's set up the interfaces**

<img width="957" height="535" alt="{9265310C-ACD2-456C-B2CC-1B51451B919E}" src="https://github.com/user-attachments/assets/6e4fa81e-044b-4ef4-8564-0ddb5adf7ce3" />

**Now, set up routing**

<img width="960" height="235" alt="{BA35F5E0-9A59-404B-981F-2261C51BD906}" src="https://github.com/user-attachments/assets/d4218f81-3851-4309-bf8c-5bb86b909689" />

**Now, let's set up DNS Forwarding**

<img width="958" height="366" alt="{E25E029D-9941-4FF9-8B00-D2C0516DC405}" src="https://github.com/user-attachments/assets/f8333833-7098-4722-a435-a1c0bc5da0ec" />

**Now we will set up SSH**

<img width="907" height="149" alt="{CFE4E0F7-6A02-4186-A0D6-5D43B3E826FC}" src="https://github.com/user-attachments/assets/bd19f9db-0044-448c-ba2d-9d856a9c2dbf" />

**Now we will do the Firewall rules**

**DMZ -> LAN**

<img width="720" height="357" alt="image" src="https://github.com/user-attachments/assets/2d7465e5-b769-4b23-addd-d3cdbe938a95" />

**(DO DEFAULT-LOG)**

**DMZ -> WAN**

<img width="958" height="198" alt="{A98EC50D-9662-462E-943B-462C551C5DC3}" src="https://github.com/user-attachments/assets/982beeee-2720-466f-80bf-61908836ccf1" />

**LAN -> DMZ**

<img width="722" height="303" alt="image" src="https://github.com/user-attachments/assets/21f08740-ab1e-4bdb-84b3-9a5289dcac04" />

**(DO DEFAULT-LOG)**

<img width="957" height="304" alt="{D4DFB370-9C00-4EDE-A5C7-3D80DF156EDC}" src="https://github.com/user-attachments/assets/ec3c8372-e324-42e8-9acd-6ab25961d5c8" />

**LAN -> WAN**

<img width="960" height="155" alt="{459DC549-3162-4379-8D28-5DBF932A71FA}" src="https://github.com/user-attachments/assets/83609026-902d-428f-b1c8-9c9b17df4d3e" />

**WAN -> DMZ**

<img width="720" height="342" alt="image" src="https://github.com/user-attachments/assets/7e0ac08a-8992-40bf-bef8-cbff3eec1dbc" />

**(DO DEFAULT-LOG)**

<img width="958" height="247" alt="{FDD623EC-5CF3-4187-A43A-FB0EBB1623C6}" src="https://github.com/user-attachments/assets/9d5a8079-49e7-46ac-b367-a98c531d3150" />

**WAN -> LAN**

<img width="963" height="326" alt="{7C932E28-7045-4DEA-8A1C-43C0F21E27B7}" src="https://github.com/user-attachments/assets/ce4af442-742e-4476-9724-1ddccf234946" />

**Setting up NAT rules**

<img width="962" height="533" alt="{498BA519-71DD-4AD9-81EE-77EB005441F5}" src="https://github.com/user-attachments/assets/ef091a2c-bf87-4e99-8cf4-99381335ffdc" />

<img width="959" height="234" alt="{3E61E7E6-AF24-4290-BCA2-B0B319F30840}" src="https://github.com/user-attachments/assets/8669b1a6-2ef2-4198-ad5e-4e177dfb69aa" />

<img width="960" height="265" alt="{F1A297D3-927E-4859-8F02-8BC21D238F4A}" src="https://github.com/user-attachments/assets/24e82381-d666-4d09-ab82-d1804e3d5fee" />

<img width="958" height="437" alt="{EFC5090F-B36C-4063-9BFB-8846E6A2AF1B}" src="https://github.com/user-attachments/assets/695f3d73-0d3a-4cd6-baf7-03e96450943e" />

**Setting up Zone policies**

<img width="963" height="548" alt="{78530758-3BBA-46BF-8850-0FB2EFFAD3B4}" src="https://github.com/user-attachments/assets/c2eb592c-cd02-41da-b6fd-a03244918cb1" />

**ICMP Rule**

<img width="959" height="300" alt="{65EB7051-2FAE-4BB4-AEF3-377674BD64A8}" src="https://github.com/user-attachments/assets/37ec81f1-bf5e-4181-9457-1f17a91e5075" />

**Admin Account**

<img width="954" height="346" alt="{54EDF7E0-6A82-4F58-AA72-ADD9AE2872FA}" src="https://github.com/user-attachments/assets/4a3e2ffd-6abc-4370-8a92-129e1fde941a" />

## Setup FW-MGMT

**Make an Account**

<img width="959" height="383" alt="{DBCCC03C-C8E2-4F4F-9828-F4C217959448}" src="https://github.com/user-attachments/assets/15a42954-58b4-4ffe-aa8b-3aeab68ae18a" />

Make Hostname

<img width="959" height="261" alt="{2AC28A3C-71FE-468C-95F3-E8EB79E3832B}" src="https://github.com/user-attachments/assets/f390907a-fcf9-469d-834c-ddb9df7f944f" />

**Reboot**

<img width="958" height="402" alt="{9442CFF7-4032-470E-AE9E-935B1CA130E0}" src="https://github.com/user-attachments/assets/748336e8-1cfc-463f-b2aa-5622ee98aefe" />

<img width="958" height="452" alt="{57969D51-EE4E-4B2B-9442-2A365A80A9EA}" src="https://github.com/user-attachments/assets/26100e4e-c7af-4fa0-bf00-26535133c19c" />

<img width="959" height="329" alt="{B8C89287-55BA-4B1E-ABD8-252625D41116}" src="https://github.com/user-attachments/assets/bb56d776-6513-402d-83b9-d129ab760f95" />

## Setup NGINX

Put the Network Device to **DMZ**

<img width="412" height="25" alt="{F01BAD25-4A7E-4555-9436-72FA84DC716C}" src="https://github.com/user-attachments/assets/b4b85426-ffad-4138-9bfb-ce2ba47728f0" />

Boot up and Login

**Add a User**

<img width="445" height="211" alt="image" src="https://github.com/user-attachments/assets/530aa192-bfc7-4e23-afb9-2a8772b26385" />

**Now, lets set up the network**

<img width="318" height="69" alt="image" src="https://github.com/user-attachments/assets/c8633a2c-f340-48e3-ab27-b170bbbeed17" />

Put this into the netplan file

<img width="983" height="395" alt="{0D7C7167-52BD-4F9D-9C9F-9484E1C0BDAF}" src="https://github.com/user-attachments/assets/7f33cc59-f05f-4ca8-8878-7b375e2be7b2" />

`sudo netplan apply`

**Hostname Setup**

<img width="640" height="123" alt="{BFFC40DC-84A1-4AB6-B959-E1D6246CE02F}" src="https://github.com/user-attachments/assets/3c1ca480-253f-46e7-9e16-90fa35220101" />

**We will need to update nginx so add this to Edge01**

<img width="956" height="302" alt="{A58FFBB0-8B37-4023-9858-C07AC0F62263}" src="https://github.com/user-attachments/assets/8eee14ed-91f3-482b-898a-81283c29e673" />

**Webpage Setup back on NGINX**

* `Sudo apt update`

* `Sudo apt install -y nginx`

* `Sudo systemctl enable nginx`

* `Sudo systemctl start nginx`

* `Sudo systemctl status nginx`

* `Cd /var/www/html`

**The webpage file**

<img width="1065" height="935" alt="image" src="https://github.com/user-attachments/assets/252fd7bf-3bba-42d8-889e-478ae08faf44" />

**(There is more in this file)**

Go back to **Edge01**

Include this within your FW Rules

<img width="1752" height="694" alt="image" src="https://github.com/user-attachments/assets/72ba0beb-404b-4f39-831d-d84061d4c5dd" />

**Nginx is not able to reach the internet anymore **

## Setup Workstation1

Network Device to **LAN**

<img width="399" height="24" alt="{46127D1D-F2B6-437F-B32A-DA0C01F6ECC7}" src="https://github.com/user-attachments/assets/8c571e00-ad9e-48cc-ae43-f6a0bce7f158" />

Bootup and Log in

* Go to Network and Sharing Center

* Ethernet Properties

* IPV4 Properties

Network Setup

<img width="893" height="615" alt="image" src="https://github.com/user-attachments/assets/0dea2bc8-1ad9-4a00-a8b0-09543be11a11" />

Rename your PC

<img width="866" height="634" alt="image" src="https://github.com/user-attachments/assets/b0789ffb-df8b-484f-ad90-56f4f98a23c4" />

## Setup Jump

**Network Device : LAN**

<img width="399" height="25" alt="image" src="https://github.com/user-attachments/assets/9e154357-9e16-4d7f-bc46-17050a8e129b" />

Boot Up **Jump**

**Guest Account and Admin Account Setup**

<img width="832" height="690" alt="image" src="https://github.com/user-attachments/assets/fd67f23c-47f2-4649-bc16-b7aefeb34f63" />

**Promote the Admin User with Sudo privileges**

<img width="421" height="36" alt="image" src="https://github.com/user-attachments/assets/55722d36-9bce-43c4-a1df-aacf716d6ec4" />

**Lock Down the Guest account**

<img width="433" height="101" alt="image" src="https://github.com/user-attachments/assets/71a546f2-f486-496b-a4c0-bb839b656295" />

## MGMT02 Setup

**Network Device: MGMT**

<img width="400" height="25" alt="image" src="https://github.com/user-attachments/assets/5fd5cbb0-7369-4b4c-9c72-510aadd3c388" />

**Boot Up MGMT02**

* Go to Network and Sharing Center

* Ethernet Properties

* IPV4 Properties

**Network Setup:**

<img width="503" height="572" alt="image" src="https://github.com/user-attachments/assets/b76c0a29-a9fa-4c50-87b9-6876957866f0" />

**Rename the PC**

<img width="861" height="386" alt="image" src="https://github.com/user-attachments/assets/63edf00d-f2b3-405a-8325-159fd125d3a7" />

**Domain Setup**

Go to **Server Manager** and **Add The Roles and Features** Below:

**Install**

<img width="753" height="409" alt="image" src="https://github.com/user-attachments/assets/28796b21-5786-41ff-abd2-f1d10691bb81" />

**Add New Forest and Root Domain**

<img width="964" height="432" alt="image" src="https://github.com/user-attachments/assets/8756750e-8a93-4a85-8405-0c750f0c18ce" />

Add This and the DSRM Password:

<img width="945" height="476" alt="image" src="https://github.com/user-attachments/assets/d4a2a26f-c83e-44df-ba31-1f4ad5305f02" />

**Check if Domain is Connected:**

<img width="510" height="181" alt="image" src="https://github.com/user-attachments/assets/e001a44b-e785-44a2-847d-0c69a2551fcf" />

**Good!**

Go to Workstation 1 and Change the DNS to the MGMT02 IP 

Then Join WKS01 to the Domain

<img width="608" height="472" alt="image" src="https://github.com/user-attachments/assets/c085acfe-da65-4666-9744-9fb7c0f328ac" />

## Setup Wazuh

Network Device: 

<img width="399" height="25" alt="image" src="https://github.com/user-attachments/assets/e4b4eeb8-da99-4636-b4a0-614284c710c7" />

**Boot and Login**

<img width="1059" height="426" alt="image" src="https://github.com/user-attachments/assets/993b3d27-53a0-4faa-be65-7491022944ef" />

**Install Wazuh**

<img width="1230" height="69" alt="image" src="https://github.com/user-attachments/assets/63a84921-6d75-41cf-a110-27cf00f372b1" />

**Its Installed **

**Save The User and Password:**

<img width="466" height="43" alt="image" src="https://github.com/user-attachments/assets/7c70f11a-233e-4285-8df6-6f54dc01bfc2" />

Login:

<img width="812" height="580" alt="image" src="https://github.com/user-attachments/assets/bb1c452d-2954-4648-b188-3878ed9df60f" />

Go Here

<img width="469" height="325" alt="image" src="https://github.com/user-attachments/assets/dd9864bc-c954-4ef1-8b16-2428a19a7c20" />

Then

<img width="235" height="137" alt="image" src="https://github.com/user-attachments/assets/3e3d1432-190c-41e9-9ecb-885058de0270" />

Then 

<img width="659" height="622" alt="image" src="https://github.com/user-attachments/assets/b8c6c42f-db07-4ab9-ac4a-3cabd6ac23da" />

Save this command 

<img width="570" height="51" alt="image" src="https://github.com/user-attachments/assets/74e4d0e0-6b12-4cdf-975d-aaea444429ef" />

## DNS MANAGER PSA

<img width="446" height="119" alt="image" src="https://github.com/user-attachments/assets/6a92f451-6324-4675-99e0-2945cb460530" />

## Wazuh Continue

## Jump Continue

<img width="878" height="390" alt="image" src="https://github.com/user-attachments/assets/729f7b9e-5c5f-4ba3-8746-083be6d0e856" />

`sudo netplan apply`

<img width="808" height="245" alt="image" src="https://github.com/user-attachments/assets/e58706ea-9774-49ee-b624-90fcc2cc1c40" />

**Install Wazuh on Jump**

* `cd /tmp`
* `curl -sO https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb`
* `ls`

**Install**

`sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='FinalAssessment' dpkg -i wazuh-agent_4.3.11-1_amd64.deb`

* `sudo systemctl daemon-reload`
* `sudo systemctl enable wazuh-agent`
* `sudo systemctl start wazuh-agent`
* `sudo systemctl status wazuh-agent`

<img width="1226" height="784" alt="image" src="https://github.com/user-attachments/assets/0be55169-d9ab-4428-ac65-f6997c82870e" />

## Back to Nginx

**Make sure to open up the firewall rule to allow it to install then revert back to that blocked nginx firewall rule**

**Install Wazuh on Nginx**

* `cd /tmp`
* `curl -sO https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb`
* `ls`

**Install**

`sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='FinalAssessment' dpkg -i wazuh-agent_4.3.11-1_amd64.deb`

* `sudo systemctl daemon-reload`
* `sudo systemctl enable wazuh-agent`
* `sudo systemctl start wazuh-agent`
* `sudo systemctl status wazuh-agent`

<img width="1196" height="807" alt="image" src="https://github.com/user-attachments/assets/813da5a0-c93d-43a6-9b1e-1914d26ddd7a" />

## Setup Travler 

**Network Device: WAN**

<img width="397" height="29" alt="image" src="https://github.com/user-attachments/assets/cc368fc6-e7c5-4ecf-b172-e8927a3093e8" />

Go to **Network Sharing Center** and **Internet Protocol Version 4**

<img width="395" height="452" alt="image" src="https://github.com/user-attachments/assets/efa7e230-bf76-4ba7-b4c1-ae2644788760" />

Change PC Name

<img width="680" height="300" alt="image" src="https://github.com/user-attachments/assets/df8635fe-ba93-409c-855a-aca0fec42a93" />

Create Admin User & Non-Admin User

<img width="239" height="41" alt="image" src="https://github.com/user-attachments/assets/2f20edcc-1094-42d4-96cd-d8ba8217c2c4" />

<img width="257" height="91" alt="image" src="https://github.com/user-attachments/assets/12630078-979e-4933-b59b-d36c7660769c" />

**Now let's test the Travler SSH - Jump - Nginx**

**Go to PowerShell **

( We had to stop here for this. My vm is having issues)

## Back to Wazuh Installs Now on Windows

Go to the Wazuh Web UI

<img width="645" height="480" alt="image" src="https://github.com/user-attachments/assets/30432060-94f7-4a54-813c-988ecc981db8" />

Remember this code:

<img width="697" height="79" alt="image" src="https://github.com/user-attachments/assets/9795baca-8cbd-4a99-9907-87834f1c4e42" />

**Run it on powershell in wks01**

<img width="842" height="86" alt="image" src="https://github.com/user-attachments/assets/ad29d6d3-894a-4abf-ad76-b807ab0fc765" />

**Then **

<img width="145" height="46" alt="image" src="https://github.com/user-attachments/assets/3b0a56b4-4dd5-4dec-a756-1d3fa2c96815" />

**Run it on Powershell**

**Do the same thing but on Travler**

<img width="856" height="234" alt="image" src="https://github.com/user-attachments/assets/a1c33cb2-dfb6-4aca-948d-72f8b60982fd" />

**Do the same thing but on Mgmt02**

<img width="839" height="162" alt="image" src="https://github.com/user-attachments/assets/322dc60c-5950-4333-ae52-b3740852e6ca" />

## Setup MGMT01 Then Wazuh Install

**Network Device: LAN**

**Boot Up and Login**

<img width="521" height="507" alt="image" src="https://github.com/user-attachments/assets/8a8ac0f7-c5f4-4386-abff-72614e8c0359" />

Set Hostname

<img width="379" height="122" alt="image" src="https://github.com/user-attachments/assets/dedfed70-bd51-4bb9-88ac-65361e87e606" />

**Reboot**

**Then Install Wazuh**

<img width="999" height="597" alt="image" src="https://github.com/user-attachments/assets/327e935b-9b5e-4971-adc9-7d5e3e420b71" />

## PTR Record Update

Let's add in our Edge01 and FW-MGMT to our Reverse and Forward Lookup Zones

**Bingo!!!**

<img width="413" height="46" alt="image" src="https://github.com/user-attachments/assets/f6506ab0-4da1-4651-a49a-e409f04345d1" />

Here is how our PTR Reords Should Look

<img width="547" height="188" alt="image" src="https://github.com/user-attachments/assets/2c6d6e31-f6f8-4d98-8f8d-15c984d6ef61" />

## Wazuh Attck

Go to MGMT02 and try to SSH to MGMT01

<img width="1006" height="857" alt="image" src="https://github.com/user-attachments/assets/e4122ce4-ccd4-4264-ba05-b16f6f8d657e" />

Go to MGMT01 and Type this

`sudo tail -20 /var/log/auth.log`

<img width="1125" height="351" alt="image" src="https://github.com/user-attachments/assets/6955e07d-8eab-4669-82d9-0ce54e5765a9" />

Go to the Wazuh Web Ui and Find This Attack

Go to your MGMT01-Joseph Secuirty Events

<img width="976" height="367" alt="image" src="https://github.com/user-attachments/assets/4c55fe0f-dc1a-445d-a4ff-8315dc785f48" />


































































































































































































