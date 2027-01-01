# Office VLAN Network Lab (Cisco Packet Tracer)

A small office network with three departments (HR, Finance, IT), built from an empty workspace, then broken on purpose and repaired. Completed December 2026.

## Equipment
- 1 Cisco 2911 router
- 1 Cisco 2960 switch
- 6 PCs, two per department

![Network topology](images/topology.png)

*Captured during setup, before the router port was turned on (red link).*

## Design
| Department | VLAN | Switch ports | Network | Gateway |
|---|---|---|---|---|
| HR | 10 | Fa0/1-2 | 192.168.10.0/24 | 192.168.10.1 |
| Finance | 20 | Fa0/3-4 | 192.168.20.0/24 | 192.168.20.1 |
| IT | 30 | Fa0/5-6 | 192.168.30.0/24 | 192.168.30.1 |

- **VLANs** keep each department on its own network.
- **A trunk** on `Gig0/1` carries all three VLANs to the router over one cable.
- **Router-on-a-stick:** three subinterfaces on `Gig0/0` route between the VLANs.
- **DHCP** on the router gives PCs their addresses. The first 10 addresses in each network are held back.

## Configuration

### Switch
```
vlan 10
 name HR
vlan 20
 name Finance
vlan 30
 name IT
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
interface range fa0/5 - 6
 switchport mode access
 switchport access vlan 30
interface gigabitEthernet0/1
 switchport mode trunk
```

### Router
```
interface gigabitEthernet0/0
 no shutdown
interface gigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp pool HR
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
ip dhcp pool Finance
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
ip dhcp pool IT
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
```

## Results

### DHCP
| HR | Finance | IT |
|---|---|---|
| ![HR PC](images/dhcp-hr.png) | ![Finance PC](images/dhcp-finance.png) | ![IT PC](images/dhcp-it.png) |

While setting up DHCP, I first gave the Finance pool the HR network by mistake, then corrected it to `192.168.20.0`.

### Communication between departments
HR reaching Finance through the router:

![Ping from HR to Finance](images/inter-vlan-ping.png)

## Troubleshooting
I caused each fault on purpose, then diagnosed and fixed it.

### Fault 1: port in the wrong VLAN
- **Symptom:** an HR PC received a Finance address (`192.168.20.13`).
- **Cause:** switch port `Fa0/1` was in VLAN 20.
- **Fix:** `switchport access vlan 10` on `Fa0/1`, then renewed the address.
- **Proof:** the PC received `192.168.10.11` and reached the other HR PC.

![Wrong address](images/fault1-wrong-address.png)

![VLAN table after the fix](images/fault1-fixed-vlans.png)

![Ping after the fix](images/fault1-fixed-ping.png)

### Fault 2: trunk turned off
- **Symptom:** an HR PC could reach HR, but not its gateway or Finance.
- **Cause:** `Gig0/1` was no longer a trunk and had returned to VLAN 1.
- **Fix:** `switchport mode trunk` on `Gig0/1`.
- **Proof:** pings to the gateway and Finance succeeded.

![Failed pings](images/fault2-pings.png)

![No trunk listed](images/fault2-no-trunk.png)

![Trunk restored](images/fault2-trunk-restored.png)

![Successful pings](images/fault2-fixed-pings.png)

## What I learned
- Find the last thing that works and the first thing that doesn't. The problem is usually between them.
- A PC that can reach its own department but not its gateway points to the path to the router.
- A trunk lets several VLANs share one cable.
