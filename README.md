Company Networking Project - Project README
==============================================
 
What this project is
---------------------
A Cisco Packet Tracer project connecting three company departments through a
single router and switch, with each department on its own VLAN and subnet,
carved out of one /24 network block.
 
What I built
------------
- 1 router (Cisco 1941) and 1 switch (2960-24TT), with the router doing
  inter-VLAN routing for all three departments (router-on-a-stick off a
  single trunk to the switch).
- 3 departments, each in its own VLAN, subnetted out of 192.168.1.0/24:
    Admin/IT     - VLAN 10 - 192.168.1.0/26     (hosts .1  - .62)
    Finance/HR   - VLAN 20 - 192.168.1.64/26    (hosts .65 - .126)
    CS/Reception - VLAN 30 - 192.168.1.128/26   (hosts .129 - .190)
- Each department has: at least one PC, a printer, and a WiFi access point.
  Admin/IT also has a smartphone on WiFi, Finance/HR has a tablet on WiFi.
- All three departments hang off the same switch, with the router handling
  routing between them so every department can reach every other department
  and the printers/PCs across departments.
 
Why it's set up this way
-------------------------
- Subnetting one /24 into three /26 blocks keeps the whole company inside a
  single address range while still giving each department its own isolated
  broadcast domain (VLAN).
- Router-on-a-stick was used since there's only one router and one switch -
  the router's single link to the switch carries all three VLANs tagged
  (802.1Q trunk), and the router does the actual routing between them on
  sub-interfaces.
- One AP per department instead of one shared AP keeps wireless devices in
  the correct department's VLAN/subnet rather than mixing traffic.
 
What I'd test/verify
---------------------
- Every PC gets an IP in its department's correct /26 range.
- A PC in Admin/IT can ping a PC/printer in Finance/HR and CS/Reception
  (proves inter-VLAN routing works).
- Wireless devices (smartphone, tablet) can join their department's AP and
  reach the rest of the network the same as a wired PC would.
- `show vlan brief` on the switch confirms each port is in the right VLAN.
- `show ip route` on the router shows all three subnets as directly
  connected.
 
Skills this demonstrates
--------------------------
Subnetting a single network block into multiple department-sized subnets,
VLAN segmentation on a shared switch, router-on-a-stick inter-VLAN routing,
and integrating wired + wireless devices into the same VLAN structure.
 
Note
----
The task-sheet text I was given for this project (referencing "ACCOUNTS" and
"DELIVERY" departments on 192.168.40.0) doesn't match this topology - this
README describes what's actually built in Company_Network.pkt (Admin/IT,
Finance/HR, CS/Reception on 192.168.1.0/24). Let me know if there's a
separate Accounts/Delivery project to document as well.
 
