# Office Network Design & Troubleshooting using Cisco Packet Tracer

## Project Overview

Designed and simulated a scalable office network using **Cisco Packet Tracer** for a 40-PC organization distributed across four departments: **HR, IT, Sales, and Marketing**. The network uses VLAN segmentation, inter-VLAN routing, IP addressing, ACL-based access control, and secure device management with SSH.

The project focuses on practical network design, connectivity testing, security, and troubleshooting in a simulated enterprise environment.

## Key Objectives

- Design a structured office network with logical departmental segmentation.
- Configure separate VLANs and subnets for HR, IT, Sales, and Marketing.
- Enable communication between departments using inter-VLAN routing.
- Provide external/internet connectivity through a router.
- Apply ACLs to restrict unauthorized traffic.
- Configure SSH for secure network-device management.
- Test connectivity, routing, security rules, and network functionality.

## Network Architecture

### VLAN & IP Addressing

| Department | VLAN | Network |
|---|---:|---|
| HR | 10 | 192.168.10.0/24 |
| IT | 20 | 192.168.40.0/24 |
| Sales | 30 | 192.168.70.0/24 |
| Marketing | 40 | 192.168.100.0/24 |

### Components

- **40 PCs** — 10 per department
- **Layer 2 switches** — departmental access switches
- **Layer 3 switch** — inter-VLAN routing
- **Router** — external/internet connectivity
- **Optional server** — shared resources
- **Cisco Packet Tracer** — network simulation and testing

### Topology

The network follows a **star topology**, with the central Layer 3 switch connecting the departmental Layer 2 switches and the router.

```text
                         Internet / External Network
                                  |
                                Router
                                  |
                           Layer 3 Switch
                     _____________|_____________
                    /             |             \
                   /              |              \
             HR Switch       IT Switch       Sales Switch
                |                |                |
             10 PCs           10 PCs           10 PCs

                         Marketing Switch
                                |
                             10 PCs
```

## Configuration & Implementation

### 1. VLAN Configuration

Each department is placed in its own VLAN to provide logical network segmentation:

- VLAN 10 → HR
- VLAN 20 → IT
- VLAN 30 → Sales
- VLAN 40 → Marketing

### 2. Inter-VLAN Routing

Configured the Layer 3 switch to route traffic between departmental VLANs while maintaining logical network separation.

### 3. IP Addressing

Assigned devices IP addresses according to the departmental subnet structure:

- HR → `192.168.10.0/24`
- IT → `192.168.40.0/24`
- Sales → `192.168.70.0/24`
- Marketing → `192.168.100.0/24`

### 4. Network Security

Implemented basic security controls including:

- **Access Control Lists (ACLs)** to restrict unauthorized traffic.
- **SSH** for secure remote management of network devices.
- VLAN segmentation to separate departmental traffic.

### 5. External Connectivity

Connected the internal Layer 3 network to an external network through a router to simulate internet access.

## Testing & Troubleshooting

The network was validated using practical connectivity and security tests.

### Connectivity Testing

- Ping between devices within the same VLAN.
- Ping between different VLANs to verify inter-VLAN routing.
- Verify routing and device reachability.
- Simulate external connectivity through the router.

### Security Testing

- Tested ACL rules to ensure unauthorized traffic was blocked.
- Verified secure SSH access to network devices.

### Troubleshooting Approach

When connectivity issues occur, the network can be investigated systematically:

1. Check physical/link status.
2. Verify VLAN assignment.
3. Check IP address and subnet configuration.
4. Verify default gateway.
5. Check trunk/access configuration.
6. Verify Layer 3 routing.
7. Inspect ACL rules.
8. Test connectivity using `ping`.
9. Identify the failing network layer and isolate the root cause.

## Results

- Successfully simulated a scalable 40-PC office network.
- Implemented departmental VLAN segmentation.
- Enabled inter-VLAN communication through a Layer 3 switch.
- Implemented basic ACL-based traffic restrictions.
- Configured secure SSH-based device management.
- Validated connectivity and security behavior using Cisco Packet Tracer simulations.

## Skills Demonstrated

**Networking:** VLANs, IP addressing, subnetting, inter-VLAN routing, routing fundamentals, ACLs, SSH, TCP/IP fundamentals, network troubleshooting

**Tools:** Cisco Packet Tracer

**Engineering Concepts:** Network architecture, logical segmentation, connectivity testing, security configuration, fault isolation and troubleshooting

## Future Enhancements

- Add firewall-based security controls.
- Implement IDS/IPS monitoring.
- Introduce QoS for traffic prioritization.
- Extend the topology with wireless access points.
- Add centralized network monitoring and logging.

## References

- Cisco Networking Academy — Introduction to Packet Tracer
- Cisco Networking Academy — VLANs and Inter-VLAN Routing
- Tanenbaum, A. S., & Wetherall, D. J. — *Computer Networks*
- Cisco Systems
