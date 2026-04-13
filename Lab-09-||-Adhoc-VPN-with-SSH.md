# Lab 09 || Adhoc VPN with SSH

## Configure edge01 (DMZ ↔ LAN)

**Add DMZ → LAN rule**

<img width="1281" height="313" alt="image" src="https://github.com/user-attachments/assets/6fcf2664-49b4-4092-8988-d45588bb3fa3" />

**Apply**

<img width="496" height="151" alt="image" src="https://github.com/user-attachments/assets/4bcca5a0-c3ec-4f05-b4ed-a56575a61d65" />


## Configure fw-mgmt (LAN ↔ MGMT)

**Add LAN → MGMT rule**

<img width="1280" height="309" alt="image" src="https://github.com/user-attachments/assets/57ae830a-38a0-4f73-a511-5a3bb79b57f9" />

**Apply**

<img width="290" height="87" alt="image" src="https://github.com/user-attachments/assets/ca1b305d-1d67-4e67-9049-23783b3718bb" />

## VERIFY BOTH FIREWALLS

**On edge01:**

`show firewall ipv4 name DMZ-TO-LAN`

<img width="584" height="712" alt="image" src="https://github.com/user-attachments/assets/cc172b47-32e1-4dbc-bc66-bc0343d9b337" />

**On fw-mgmt:**

`show firewall ipv4 name LAN-TO-MGMT`

<img width="363" height="189" alt="image" src="https://github.com/user-attachments/assets/5f19369b-207d-4268-85be-c38bb2b903fd" />

## GO TO TRAVELER

**Test SSH to Jump**

<img width="838" height="459" alt="image" src="https://github.com/user-attachments/assets/52da11d6-2f36-4bf6-b66b-a7dea8204e20" />

**Exit back to powershell**

## Apply netsh and reg

<img width="955" height="130" alt="image" src="https://github.com/user-attachments/assets/a93e058c-8b10-4868-96e7-351075c1825c" />

## Create SSH Tunnel

<img width="1039" height="833" alt="image" src="https://github.com/user-attachments/assets/a2be44be-b93b-46e6-b880-a35018436771" />

## Open RDP

**Type: mstsc**

<img width="761" height="630" alt="image" src="https://github.com/user-attachments/assets/34b4a815-3117-4b96-8667-4600ed364d0c" />

## Connect

<img width="512" height="321" alt="image" src="https://github.com/user-attachments/assets/88c7aa33-592d-4ed5-af96-f667fd799e93" />

**Type your User and Password**

<img width="577" height="426" alt="image" src="https://github.com/user-attachments/assets/3891f142-02fe-4266-897d-1421c33d22d4" />

**Success**

<img width="1924" height="983" alt="image" src="https://github.com/user-attachments/assets/6e89d6c0-ae16-4528-b9e4-e96362020e4b" />

# Deliverable 1.  Provide a link to a short google drive based video that illustrates your successful RDP connection, and also includes showing your SSH command (via PuTTY or Powershell).  Make sure to document this because it is a commonly used method to access Windows systems via a SSH jump box.

[Lab 9 Adhoc VPN with SSH Recording](https://youtu.be/Zadyfhn4bfM)

# Deliverable 2.  We have made significant changes to our network over the past few weeks. Provide a link to an updated network diagram.

<img width="1536" height="1024" alt="Corporate network diagram with SSH tunneling" src="https://github.com/user-attachments/assets/2629d8c8-aa41-44cd-9391-371543cb6075" />











