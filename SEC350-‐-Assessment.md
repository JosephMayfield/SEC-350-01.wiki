## Your Systems

<img width="298" height="96" alt="image" src="https://github.com/user-attachments/assets/2d2789b7-d365-4fa1-a1b1-6d4ff0748241" />

## New Passwords

<img width="624" height="131" alt="image" src="https://github.com/user-attachments/assets/3c162ca5-8ce7-42f9-b001-ce1b34aeeb64" />

## Overview

<img width="654" height="500" alt="image" src="https://github.com/user-attachments/assets/03201d8c-c254-43d4-85e2-106272100a66" />

* RW is gone; reuse that WAN IP address for Traveler
* FW1 is gone; reuse WAN IP for Edge01 and configure interfaces just as you did for FW1
* Web01 is history; replaced with a new Nginx web server using same IP as Web01
* You have a new server to assign DHCP addresses within the LAN (pick your own IP in the LAN segment)
* WKS01 obtains a leased IP from DHCP

## Network Assignments

You will see your new systems in the IP Assignments spreadsheet  on the home page of our Canvas shell (likely next to the old ones).  Be very careful with your WAN ip addresses (edge01's eth0 interface and Travelers interface).  Use your assigned IP and no one else's.

<img width="1376" height="147" alt="image" src="https://github.com/user-attachments/assets/6e37056f-8d57-4703-8388-c2aa9bf00a20" />

## edge01 setup

Login on **edge01**

<img width="832" height="232" alt="image" src="https://github.com/user-attachments/assets/3e79ca4f-d81e-44f0-8754-33e879d79d1f" />

First thing to do is setup hostname

<img width="512" height="277" alt="image" src="https://github.com/user-attachments/assets/c6fabfe9-3c32-44e4-8dcc-4b41e46fc7ef" />

Run the reboot command to apply the new hostname and commands you ran

Username should now be edge01-joseph

<img width="827" height="264" alt="image" src="https://github.com/user-attachments/assets/7e4366a0-e811-4dd2-a852-2b69832f1f4d" />

### Now, let's set up the interfaces

<img width="719" height="307" alt="image" src="https://github.com/user-attachments/assets/7654f2d3-8667-4f53-8ef7-35f72bad04ce" />

### Now, set up routing

<img width="720" height="283" alt="image" src="https://github.com/user-attachments/assets/a6152d7e-3e53-40fe-8d62-4e00cdbd52a6" />

### Now, let's set up DNS Forwarding

<img width="721" height="399" alt="image" src="https://github.com/user-attachments/assets/00c8b200-adae-47ff-a9f9-f89e13e072fa" />

### Now we will  set up SSH

<img width="609" height="140" alt="image" src="https://github.com/user-attachments/assets/2fb3321e-efe1-4a68-91c3-8277e88fe232" />

### Now we will do the Firewall rules

**DMZ -> LAN**

<img width="720" height="357" alt="image" src="https://github.com/user-attachments/assets/2bd39149-90b9-44f7-9a76-8de689f2fe70" />

**DMZ -> WAN**

<img width="719" height="147" alt="image" src="https://github.com/user-attachments/assets/f3e2f2ad-8ed6-4e9b-ad96-b55174be7402" />

**LAN -> DMZ**

<img width="722" height="303" alt="image" src="https://github.com/user-attachments/assets/0a6224bd-d14e-4da3-a300-016b65b3b97c" />

<img width="723" height="227" alt="image" src="https://github.com/user-attachments/assets/bccd56de-fe6c-43ea-a8d3-00d2a2d1e630" />

**LAN -> WAN**

<img width="721" height="112" alt="image" src="https://github.com/user-attachments/assets/aa6a642d-0797-4599-9bc0-f3eac5d0d9e4" />

**WAN -> DMZ**

<img width="720" height="342" alt="image" src="https://github.com/user-attachments/assets/6af94af1-1c01-4191-954c-44c1f79d64e9" />

<img width="721" height="182" alt="image" src="https://github.com/user-attachments/assets/2ea905b2-b14e-4bab-97a1-31f02cbb9171" />

**WAN -> LAN**

<img width="720" height="247" alt="image" src="https://github.com/user-attachments/assets/114eae5f-ca46-49be-b7c0-55441e8393e4" />

### Setting up NAT rules

<img width="721" height="404" alt="image" src="https://github.com/user-attachments/assets/fe7b46e2-f9e8-4fee-86f7-03818c313a0d" />

<img width="722" height="179" alt="image" src="https://github.com/user-attachments/assets/4e741305-5d0b-42e6-962a-b1ddcb58f2c7" />

<img width="722" height="179" alt="image" src="https://github.com/user-attachments/assets/d757995d-cfb0-4393-a22b-75eebcaedc62" />

<img width="719" height="294" alt="image" src="https://github.com/user-attachments/assets/4d5c1ac4-7669-400f-acec-890215a0bffc" />

### Setting up Zone policies

<img width="1017" height="566" alt="image" src="https://github.com/user-attachments/assets/6d461eec-76ea-4bdc-9dd2-afbf5975ee02" />

### Forgot to add this below

<img width="1026" height="275" alt="image" src="https://github.com/user-attachments/assets/228027a8-9c26-46de-b420-eb31e1080f2d" />

For now, edge01 is all set up...

## Setting up NGINX

Take a snapshot of your VM

<img width="200" height="21" alt="image" src="https://github.com/user-attachments/assets/ed21ce1f-3a57-4e4d-8298-075321a99bed" />

Set the network adapter to the DMZ network

<img width="402" height="27" alt="image" src="https://github.com/user-attachments/assets/ed19f78e-06f7-4045-8e35-769b987115b6" />

Boot up the NGINX VM and Login

<img width="508" height="160" alt="image" src="https://github.com/user-attachments/assets/45d68357-eef3-476b-8d50-cd7803f97913" />

Add a new user

<img width="445" height="211" alt="image" src="https://github.com/user-attachments/assets/dbeee243-34e6-4f86-ad52-dc0d1de11b09" />




























