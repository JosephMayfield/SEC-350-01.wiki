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








