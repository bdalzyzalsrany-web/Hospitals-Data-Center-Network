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

## Technologies

| Technology | Purpose |
| --- | --- |
| VLANs and 802.1Q | Network segmentation and trunking |
| OSPF | Dynamic routing |
| IPsec VPN | Site-to-site secure connectivity |
| ACLs | Traffic filtering and hospital isolation |
| DHCP | IP address assignment |
| SSH | Remote device administration |
| Syslog and NTP | Centralized logging and time synchronization |
| PVST | Layer 2 loop prevention |

## Testing and troubleshooting

The project includes connectivity testing using ping, routing and VLAN verification, trunk inspection, and ACL checks. Central server connectivity to hospital servers was tested successfully during the simulation.

## How to explore the project

Open the Packet Tracer project file in Cisco Packet Tracer to inspect the topology, device configurations and connectivity.

## Scope and limitations

This is an educational network simulation, not a deployed hospital production network. Future improvements could include redundancy, firewall integration, expanded monitoring and documented test cases.

## Author

Abdulaziz Alsarrani — Computer Engineering graduate, Yanbu Industrial College.
