# IS-IS Routing Protocol Lab v2 (GNS3)

Lab IS-IS (Level-2 only) ដែលមាន Router ៤ គ្រឿង (R1–R4) ភ្ជាប់ជារាងការ៉េ និង VPCS ៨ គ្រឿង (PC1–PC8)។

## Topology

```
          PC1 (LAN1)                         PC3 (LAN3)
       192.168.11.0/24                    192.168.12.0/24
              | g2/0                             | g2/0
PC2 ---- g3/0 [R1] g0/0 ---- 10.1.12.0/24 ---- g0/0 [R2] g3/0 ---- PC4
(LAN2)        | g1/0                             | g1/0       (LAN4)
192.168.21.0/24                                         192.168.22.0/24
              |                                  |
        10.1.13.0/24                       10.1.24.0/24
              |                                  |
              | g0/0                             | g0/0
PC5 ---- g2/0 [R3] g1/0 ---- 10.1.34.0/24 ---- g1/0 [R4] g2/0 ---- PC7
(LAN5)        | g3/0                             | g3/0       (LAN7)
192.168.13.0/24                                         192.168.14.0/24
              |                                  |
          PC6 (LAN6)                         PC8 (LAN8)
       192.168.23.0/24                    192.168.24.0/24
```

## តារាង IP Address

| Device | Interface | ភ្ជាប់ទៅ   | IP Address        | Network          |
|--------|-----------|------------|-------------------|------------------|
| R1     | Lo0       | -          | 1.1.1.1/32        | -                |
| R1     | g0/0      | R2 g0/0    | 10.1.12.1/24      | 10.1.12.0/24     |
| R1     | g1/0      | R3 g0/0    | 10.1.13.1/24      | 10.1.13.0/24     |
| R1     | g2/0      | PC1 (LAN1) | 192.168.11.1/24   | 192.168.11.0/24  |
| R1     | g3/0      | PC2 (LAN2) | 192.168.21.1/24   | 192.168.21.0/24  |
| R2     | Lo0       | -          | 2.2.2.2/32        | -                |
| R2     | g0/0      | R1 g0/0    | 10.1.12.2/24      | 10.1.12.0/24     |
| R2     | g1/0      | R4 g0/0    | 10.1.24.2/24      | 10.1.24.0/24     |
| R2     | g2/0      | PC3 (LAN3) | 192.168.12.1/24   | 192.168.12.0/24  |
| R2     | g3/0      | PC4 (LAN4) | 192.168.22.1/24   | 192.168.22.0/24  |
| R3     | Lo0       | -          | 3.3.3.3/32        | -                |
| R3     | g0/0      | R1 g1/0    | 10.1.13.3/24      | 10.1.13.0/24     |
| R3     | g1/0      | R4 g1/0    | 10.1.34.3/24      | 10.1.34.0/24     |
| R3     | g2/0      | PC5 (LAN5) | 192.168.13.1/24   | 192.168.13.0/24  |
| R3     | g3/0      | PC6 (LAN6) | 192.168.23.1/24   | 192.168.23.0/24  |
| R4     | Lo0       | -          | 4.4.4.4/32        | -                |
| R4     | g0/0      | R2 g1/0    | 10.1.24.4/24      | 10.1.24.0/24     |
| R4     | g1/0      | R3 g1/0    | 10.1.34.4/24      | 10.1.34.0/24     |
| R4     | g2/0      | PC7 (LAN7) | 192.168.14.1/24   | 192.168.14.0/24  |
| R4     | g3/0      | PC8 (LAN8) | 192.168.24.1/24   | 192.168.24.0/24  |

| PC  | IP Address        | Gateway       |
|-----|-------------------|---------------|
| PC1 | 192.168.11.10/24  | 192.168.11.1  |
| PC2 | 192.168.21.10/24  | 192.168.21.1  |
| PC3 | 192.168.12.10/24  | 192.168.12.1  |
| PC4 | 192.168.22.10/24  | 192.168.22.1  |
| PC5 | 192.168.13.10/24  | 192.168.13.1  |
| PC6 | 192.168.23.10/24  | 192.168.23.1  |
| PC7 | 192.168.14.10/24  | 192.168.14.1  |
| PC8 | 192.168.24.10/24  | 192.168.24.1  |

## IS-IS NET Address

| Router | NET                        | Area | System ID      | Level         |
|--------|----------------------------|------|----------------|---------------|
| R1     | 49.0001.0000.0000.0001.00  | 0001 | 0000.0000.0001 | level-2-only  |
| R2     | 49.0001.0000.0000.0002.00  | 0001 | 0000.0000.0002 | level-2-only  |
| R3     | 49.0001.0000.0000.0003.00  | 0001 | 0000.0000.0003 | level-2-only  |
| R4     | 49.0001.0000.0000.0004.00  | 0001 | 0000.0000.0004 | level-2-only  |

---

## R1 Configuration

```
enable
configure terminal
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 ip router isis
!
interface GigabitEthernet0/0
 description To-R2
 ip address 10.1.12.1 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet1/0
 description To-R3
 ip address 10.1.13.1 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet2/0
 description To-PC1-LAN1
 ip address 192.168.11.1 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet3/0
 description To-PC2-LAN2
 ip address 192.168.21.1 255.255.255.0
 ip router isis
 no shutdown
!
router isis
 net 49.0001.0000.0000.0001.00
 is-type level-2-only
!
end
write memory
```

## R2 Configuration

```
enable
configure terminal
hostname R2
!
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
 ip router isis
!
interface GigabitEthernet0/0
 description To-R1
 ip address 10.1.12.2 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet1/0
 description To-R4
 ip address 10.1.24.2 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet2/0
 description To-PC3-LAN3
 ip address 192.168.12.1 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet3/0
 description To-PC4-LAN4
 ip address 192.168.22.1 255.255.255.0
 ip router isis
 no shutdown
!
router isis
 net 49.0001.0000.0000.0002.00
 is-type level-2-only
!
end
write memory
```

## R3 Configuration

```
enable
configure terminal
hostname R3
!
interface Loopback0
 ip address 3.3.3.3 255.255.255.255
 ip router isis
!
interface GigabitEthernet0/0
 description To-R1
 ip address 10.1.13.3 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet1/0
 description To-R4
 ip address 10.1.34.3 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet2/0
 description To-PC5-LAN5
 ip address 192.168.13.1 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet3/0
 description To-PC6-LAN6
 ip address 192.168.23.1 255.255.255.0
 ip router isis
 no shutdown
!
router isis
 net 49.0001.0000.0000.0003.00
 is-type level-2-only
!
end
write memory
```

## R4 Configuration

```
enable
configure terminal
hostname R4
!
interface Loopback0
 ip address 4.4.4.4 255.255.255.255
 ip router isis
!
interface GigabitEthernet0/0
 description To-R2
 ip address 10.1.24.4 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet1/0
 description To-R3
 ip address 10.1.34.4 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet2/0
 description To-PC7-LAN7
 ip address 192.168.14.1 255.255.255.0
 ip router isis
 no shutdown
!
interface GigabitEthernet3/0
 description To-PC8-LAN8
 ip address 192.168.24.1 255.255.255.0
 ip router isis
 no shutdown
!
router isis
 net 49.0001.0000.0000.0004.00
 is-type level-2-only
!
end
write memory
```

---

## VPCS Configuration

```
PC1> ip 192.168.11.10 255.255.255.0 192.168.11.1
PC1> save

PC2> ip 192.168.21.10 255.255.255.0 192.168.21.1
PC2> save

PC3> ip 192.168.12.10 255.255.255.0 192.168.12.1
PC3> save

PC4> ip 192.168.22.10 255.255.255.0 192.168.22.1
PC4> save

PC5> ip 192.168.13.10 255.255.255.0 192.168.13.1
PC5> save

PC6> ip 192.168.23.10 255.255.255.0 192.168.23.1
PC6> save

PC7> ip 192.168.14.10 255.255.255.0 192.168.14.1
PC7> save

PC8> ip 192.168.24.10 255.255.255.0 192.168.24.1
PC8> save
```

---

## ការផ្ទៀងផ្ទាត់ (Verification)

នៅលើ Router នីមួយៗ៖

```
show ip interface brief
show isis neighbors
show isis database
show ip route isis
show clns interface
```

លទ្ធផលដែលរំពឹងទុក៖

- `show isis neighbors` — R1 ឃើញ R2 និង R3, R2 ឃើញ R1 និង R4, R3 ឃើញ R1 និង R4, R4 ឃើញ R2 និង R3 (Type **L2**, State **UP**)
- `show ip route isis` — Router នីមួយៗរៀន Route ប្រភេទ `i L2` ទៅកាន់ LAN ទាំង ៨ និង Loopback របស់ Router ផ្សេងទៀត

តេស្ត Ping ពី PC៖

```
PC1> ping 192.168.24.10     (PC1 -> PC8, ឆ្លងកាត់ដល់ជ្រុងម្ខាង)
PC2> ping 192.168.14.10     (PC2 -> PC7)
PC5> ping 192.168.22.10     (PC5 -> PC4)
PC1> trace 192.168.24.10
```

## ចំណាំ (Optional)

ដើម្បីកុំឲ្យ Router ផ្ញើ IS-IS Hello ទៅកាន់ PC នៅលើ LAN ប៉ុន្តែនៅតែ Advertise Network នោះ អាចប្រើ `passive-interface` (ឧទាហរណ៍នៅលើ R1)៖

```
router isis
 passive-interface GigabitEthernet2/0
 passive-interface GigabitEthernet3/0
 passive-interface Loopback0
```
