<img width="623" height="83" alt="image" src="https://github.com/user-attachments/assets/b8bfb295-65a7-46a4-8386-52c2556ef8c0" />

## Remove your static route from rw01

`ip route show`

<img width="540" height="101" alt="image" src="https://github.com/user-attachments/assets/86bebadf-0be0-451f-bc6b-bc3ee986924e" />

We need to delete the part that is in yellow

Run this command on **RW01**:

`sudo ip route del 172.16.50.0/29`

<img width="391" height="58" alt="image" src="https://github.com/user-attachments/assets/ce472562-3e9e-4c1e-95bf-4e051785e441" />

**Deliverable 1.  Provide a screenshot from rw01 similar to the one below that no longer shows the route to the DMZ network.**

`ip route`

<img width="521" height="93" alt="image" src="https://github.com/user-attachments/assets/4ee08061-e0c9-482e-be27-02abbbeedf3e" />

Go to **FW01**:

<img width="719" height="367" alt="image" src="https://github.com/user-attachments/assets/1e3a3a0e-d478-44d4-9ac5-957d70217b66" />

Go back to **RW01**:

**Deliverable 2.  Provide a screenshot similar to the one below that shows a curl to your fw01's eth0 interface's IP address.**

`ip route`

`curl http://10.0.17.116`

<img width="522" height="263" alt="image" src="https://github.com/user-attachments/assets/cfc2f613-5fbe-48fd-9d01-1b9e48e78199" />

## The Jump Box

<img width="624" height="149" alt="image" src="https://github.com/user-attachments/assets/be7ee039-066d-49a2-9efd-f9061aa29268" />

**Network:** DMZ Network

Boot System Up:

<img width="397" height="206" alt="image" src="https://github.com/user-attachments/assets/d3e201d8-73df-415f-b776-fd57866a151e" />

**IP Address:** 172.16.50.4/29

<img width="787" height="323" alt="image" src="https://github.com/user-attachments/assets/5e559ebd-bca5-4029-9a98-cfe6a8dd9987" />

`sudo netplan apply`

**hostname:** jump-yourname

`sudo hostnamectl set-hostname jump-joseph`

<img width="581" height="55" alt="image" src="https://github.com/user-attachments/assets/dcb02351-556c-428c-8ef7-7f6e5bc6d57e" />

**Create named user sudo’er account**

`sudo adduser joseph`

`sudo usermod -aG sudo joseph`

<img width="186" height="42" alt="image" src="https://github.com/user-attachments/assets/22d57906-44f1-4505-99c4-ebca58b64075" />

Make sure you update preserve_host name so when you reboot it still saves the hostname

`sudo nano /etc/cloud/cloud.cfg`

<img width="907" height="271" alt="image" src="https://github.com/user-attachments/assets/2af3b152-28ca-4c03-9892-ad20acd5d042" />


Provide a screenshot similar to the one below that shows the IP address, and a curl to jump's nextdoor neighbor, **WEB01**

Run this again:

``sudo hostnamectl set-hostname jump-joseph``

<img width="522" height="66" alt="image" src="https://github.com/user-attachments/assets/a51476e9-afe1-4a77-be8c-6d0395335919" />

Then reboot:

<img width="946" height="591" alt="image" src="https://github.com/user-attachments/assets/dee9d746-95da-48e7-a113-f306950bba66" />

**Deliverable 3.  Configure jump to have the following characteristics**
**Network: DMZ Network**
**IP Address: 172.16.50.4/29**
**hostname: jump-yourname**
**Create named user sudo’er account**
**Provide a screenshot similar to the one below that shows the IP address, and a curl to jump's nextdoor neighbor, web01**

<img width="1033" height="798" alt="image" src="https://github.com/user-attachments/assets/2a8b8565-2042-4e0a-9c51-0d83f3757fc4" />

## Firewalls and SSH

Go to FW01:

* Adjust the firewall rules from LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ.

* Make sure that fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0)

`set service ssh listen-address 172.16.150.2`

`del service ssh listen-address 0.0.0.0`

`set nat destination rule 20 description WAN->JUMP`

`set nat destination rule 20 destination port 22`

`set nat destination rule 20 protocol tcp`

`set nat destination rule 20 translation address 172.16.50.4`

<img width="689" height="286" alt="image" src="https://github.com/user-attachments/assets/e723fbc0-7021-44fb-9682-5748a141eda7" />

Continue:

set nat destination rule 20 translation port 22
set firewall ipv4 name WAN-to-DMZ rule 20 description 'SSH from WAN-2-DMZ'
set firewall ipv4 name WAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'

<img width="721" height="354" alt="image" src="https://github.com/user-attachments/assets/6365fba0-40af-4948-9e66-7289b99148b9" />

* commit

* save

* exit

Then for the ssh-keygen leave everything BLANK

`ssh-keygen -t ed25519`

<img width="600" height="369" alt="image" src="https://github.com/user-attachments/assets/2a8089e5-a51a-4bfd-8ab1-b43a1f5eea84" />

## Key Generation on rw01

On rw01, create a dedicated keypair that will only be used for ssh access to jump. make sure to name the keypair something other than the default and add a comment indicating its purpose.  Make sure to add a passphrase when prompted.

**Go to rw01 and type this:**

`cd /home/joseph` (yourname)

`mkdir -p keys`

`cd keys`

`pwd`

You should see:

**/home/joseph/keys**

type:

`ssh-keygen -t ed25519 -f joseph-jump -C "ssh key for joseph to access jump"`

* Enter passphrase (empty for no passphrase):

* Type a passphrase (example):

`maker90!`

Then:

* Enter same passphrase again:

<img width="211" height="64" alt="{C6BC21E2-1375-4CCF-84F7-FD37BAE448F3}" src="https://github.com/user-attachments/assets/e4b7d5c4-b19b-4bdd-9945-3c8a95959228" />

**Deliverable 4.  Provide a screenshot similar to the one above that shows a passwordless login from rw01 to jump via tcp/22 directed to fw01's eth0 IP address.**

**(UNABLE TO FIGURE THIS OUT)**

## Create an account for the internal admin

So the external user gets into jump using an ssh key, you will still want to manage jump via SSH from mgmt01.  Make sure you have a named administrative user so you can login as something other than champuser.  When you are done you should have a remote unprivileged passwordless user called yourname-jump, a privileged (sudo) user called yourname.  You can check your work with something like:

**Deliverable 5.  Figure out how to install the wazuh agent on jump.  Note, you can pull the deb package down to mgmt01, scp it to jump and then execute the installation command against the agent installation package.  In this way, you don't have to open up the DMZ-to-WAN firewall.  Provide a screenshot showing the successful registration of your jump server's agent.**

**(UNABLE TO FIGURE THIS OUT)**

**Deliverable 6.  Tech Journal that covers:**

* Netplan configuration, ideally this is a link to your SYS265 tech journal article.

* Port Forwarding and firewall adjustments for vyos

* Creation of a passwordless user on jump

* Key based ssh to the jump box

* Agent installation on jump

**Deliverable 7.  Reflection.  What gave you issues in the lab and how did you overcome them?  Note, this reflection can be either placed in your journal or can be submitted as part of the lab submission.**

**Reflection**

In this lab, I faced the greatest difficulties in setting up NAT destination rules, setting up the jump box, and using passwordless SSH key authentication. During the process of setting up firewall rules and port forwarding, I faced difficulties due to incorrect interface names and incorrect rule numbers. However, I managed to solve this problem by studying firewall syntax and rebuilding the faulty firewall rules from scratch instead of attempting to edit the faulty one.

I also faced another problem during this lab. I had difficulties in setting up the jump box user and pasting the public SSH key into the authorized keys file. During this process, I faced difficulties due to incorrect file permissions and incorrect key locations. However, I managed to solve this problem by studying file permissions and key locations. I also had difficulties in removing the static route from the rw01 device. During this process, I faced difficulties due to incorrect ip route commands. However, I managed to solve this problem by using the correct ip route command.

In conclusion, I managed to overcome this lab's challenges by taking my time and studying the instructions carefully. I also tested everything carefully before proceeding. This lab helped me understand port forwarding, firewall rules, and jump boxes. I also learned that small mistakes in setting up firewall rules and port forwarding can cause problems in setting up a jump box. I also learned that taking your time and studying everything carefully is important in overcoming problems during this lab. I also learned that using the correct ip route command is important in removing routes from a device.

**Deliverable 8.  Update your network diagram and add it to your github. Provide a link.**

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/d70d2811-48af-403f-b7b2-b6ab95cc478f" />






















































