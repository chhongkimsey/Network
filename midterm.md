
# VLAN, EtherChannel & Inter-VLAN Routing Lab

Complete configuration for the lab. Replace `YourName` with your actual name everywhere it appears.

**PC-to-VLAN mapping:**

| PC | Switch/Port | VLAN | IP |
|---|---|---|---|
| PC1 | S2 Fa0/7 | 10 (Student) | 192.168.10.11 |
| PC2 | S2 Fa0/8 | 20 (Lecture) | 192.168.20.11 |
| PC3 | S2 Fa0/9 | 30 (IT) | 192.168.30.11 |
| PC4 | S3 Fa0/9 | 10 (Student) | 192.168.10.12 |
| PC5 | S3 Fa0/8 | 20 (Lecture) | 192.168.20.12 |
| PC6 | S3 Fa0/7 | 30 (IT) | 192.168.30.12 |

---

## S1 Configuration

```
enable
configure terminal
hostname YourName_S1
enable secret YourName

vlan 10
 name Student
vlan 20
 name Lecture
vlan 30
 name IT
exit

! --- EtherChannel to S2 (LACP, active) ---
interface range fa0/1 - 2
 channel-group 1 mode active
 exit

! --- EtherChannel to S3 (PAgP, desirable) ---
interface range fa0/3 - 4
 channel-group 2 mode desirable
 exit

! --- Trunk the Port-Channels ---
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 exit
interface port-channel 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 exit

! --- Trunk to Router ---
interface gig0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 exit

! --- Rapid PVST+ ---
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary

end
copy running-config startup-config
```

## S2 Configuration

```
enable
configure terminal
hostname YourName_S2
enable secret YourName

vlan 10
 name Student
vlan 20
 name Lecture
vlan 30
 name IT
exit

! --- EtherChannel to S1 (LACP, active) ---
interface range fa0/1 - 2
 channel-group 1 mode active
 exit

! --- EtherChannel to S3 (LACP, active) ---
interface range fa0/5 - 6
 channel-group 3 mode active
 exit

! --- Trunk the Port-Channels ---
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 exit
interface port-channel 3
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 exit

! --- Access ports ---
interface fa0/7
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
interface fa0/8
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
interface fa0/9
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit

! --- Rapid PVST+ ---
spanning-tree mode rapid-pvst
spanning-tree vlan 20 root primary
spanning-tree vlan 10 root secondary

end
copy running-config startup-config
```

## S3 Configuration

```
enable
configure terminal
hostname YourName_S3
enable secret YourName

vlan 10
 name Student
vlan 20
 name Lecture
vlan 30
 name IT
exit

! --- EtherChannel to S1 (PAgP, desirable) ---
interface range fa0/3 - 4
 channel-group 2 mode desirable
 exit

! --- EtherChannel to S2 (LACP, active) ---
interface range fa0/5 - 6
 channel-group 3 mode active
 exit

! --- Trunk the Port-Channels ---
interface port-channel 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 exit
interface port-channel 3
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 exit

! --- Access ports ---
interface fa0/9
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
interface fa0/8
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
interface fa0/7
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit

! --- Rapid PVST+ ---
spanning-tree mode rapid-pvst

end
copy running-config startup-config
```

## Router Configuration (Router-on-a-Stick)

```
enable
configure terminal
hostname YourName_R1
enable secret YourName

! --- Physical interface: no IP, just bring it up ---
interface gig0/0
 no shutdown
 exit

! --- Sub-interfaces ---
interface gig0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit
interface gig0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 exit
interface gig0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 exit

end
copy running-config startup-config
```

## PC Configuration (Desktop → IP Configuration)

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| PC4 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC5 | 192.168.20.12 | 255.255.255.0 | 192.168.20.1 |
| PC6 | 192.168.30.12 | 255.255.255.0 | 192.168.30.1 |

## Verification Commands

```
show etherchannel summary        ! Po1, Po2, Po3 should show (SU) with ports (P)
show interfaces trunk            ! Confirms trunks and allowed VLANs 10,20,30
show vlan brief                  ! Confirms VLAN names and port assignments
show spanning-tree vlan 10       ! S1 should say "This bridge is the root"
show spanning-tree vlan 20       ! S2 should say "This bridge is the root"
```

Test from PC1's Command Prompt:
- Same-VLAN: `ping 192.168.10.12` (PC1 → PC4)
- Inter-VLAN: `ping 192.168.20.11` and `ping 192.168.30.11`

## Notes

- Configure `channel-group` on **both** sides with compatible modes (active↔active for LACP, desirable↔desirable for PAgP)
- If a Port-Channel shows (SD) in `show etherchannel summary`, do `shutdown` then `no shutdown` on the physical range to re-negotiate
- The first inter-VLAN ping sometimes times out once due to ARP — ping twice before assuming a config problem
