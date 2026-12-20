# Hospitals Data Center Network

A Cisco Packet Tracer simulation designed to connect three hospital networks to a centralized data center while maintaining network segmentation and controlled access.

## Project objectives

- Centralize network administration and monitoring.
- Segment hospital departments using VLANs.
- Enable secure site-to-site communication with IPsec VPNs.
- Restrict unauthorized communication between hospitals.

## Network architecture

The simulated topology includes a central data center with a core switch and router, three hospital routers, and three floor switches per hospital. Hospital networks include departmental VLANs, local servers, wireless access and voice services.

## Network Topology

![Hospital network topology](Screenshot%202026-12-09%20153241.png)

## Technologies and protocols

| Technology | Purpose |
| --- | --- |
| Cisco Packet Tracer | Network simulation and validation |
| Cisco IOS CLI | Router and switch configuration |
| IPv4 addressing and subnetting | Logical addressing of LAN and WAN networks |
| VLANs | Departmental network segmentation |
| IEEE 802.1Q | VLAN tagging across trunk links |
| Router-on-a-stick | Inter-VLAN routing using router subinterfaces |
| Access and trunk ports | Endpoint connectivity and VLAN transport |
| PVST | Layer 2 loop prevention |
| OSPF (Area 0) | Dynamic routing across sites |
| Site-to-site IPsec VPN | Secure connectivity between hospitals and the data center |
| IKE / ISAKMP | VPN negotiation and key management |
| IPsec ESP and transform sets | VPN traffic protection |
| Crypto maps | Applying IPsec policies to WAN interfaces |
| Extended ACLs | Traffic filtering and inter-hospital isolation |
| DHCP | Automatic IPv4 address assignment |
| DHCP relay | Forwarding DHCP requests across subnets |
| SSH v2 | Secure remote device administration |
| Syslog | Centralized event logging |
| NTP | Network-wide time synchronization |
| TFTP | Network file transfer |
| CDP | Cisco neighbor discovery and troubleshooting |
| Wireless access points | Wireless client connectivity |
| Voice VLANs | Separation of IP telephony traffic |
| Cisco IP telephony | Simulated voice services |
| ICMP | Connectivity testing and troubleshooting |

## Testing and troubleshooting

The project includes connectivity testing using ping, routing and VLAN verification, trunk inspection, and ACL checks. Central server connectivity to hospital servers was tested successfully during the simulation.

## How to explore the project

Open the Packet Tracer project file in Cisco Packet Tracer to inspect the topology, device configurations and connectivity.

## Scope and limitations

This is an educational network simulation, not a deployed hospital production network. Future improvements could include redundancy, firewall integration, expanded monitoring and documented test cases.

## Author

Abdulaziz Alsarrani — Computer Engineering graduate, Yanbu Industrial College.
