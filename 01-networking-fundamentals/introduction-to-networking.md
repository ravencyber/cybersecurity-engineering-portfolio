# Lab 001 — Introduction to Networking

## Objective

Understand basic networking concepts and identify network interfaces using Linux commands.

## Lab Environment

- Host OS: Windows
- Virtualization: Oracle VirtualBox
- Guest OS: Kali Linux

## Networking Fundamentals

A computer network is a group of connected devices that communicate and share information and resources.

### Types of Networks

| Network | Description |
| --- | --- |
| LAN | Local Area Network |
| WAN | Wide Area Network |
| Internet | Global system of interconnected networks |

## Practical Exercise

### Identify Network Interfaces

Command used:

```bash
ip -4 addr
```

This command displays the IPv4 addresses assigned to network interfaces.

### Network Interfaces

- lo: Loopback interface for internal communication.
- eth0: First Ethernet interface.
- eth1: Second Ethernet interface, when present.

## Actual Lab Results

| Interface | IPv4 Address | Description |
| --- | --- | --- |
| lo | 127.0.0.1/8 | Loopback interface |
| eth0 | 10.0.2.15/24 | VirtualBox NAT interface |
| eth1 | 10.10.1.10/24 | Lab network interface |

## Network Diagram
```text
Kali Linux
    |
    |--- lo (127.0.0.1/8)
    |    Loopback Interface
    |
    |--- eth0 (10.0.2.15/24)
    |    NAT Network
    |
    |--- eth1 (10.10.1.10/24)
         Lab Network
```
## Observations and Findings

- Successfully identified three network interfaces.
- The loopback interface allows internal communication.
- The eth0 interface has a dynamically assigned IPv4 address.
- The eth1 interface has an IPv4 address with an unlimited lifetime.
- Both Ethernet interfaces are in the UP state.


## Lab Evidence

The following screenshot shows the actual output of the `ip -4 addr` command in Kali Linux.

![Lab 001 - Network Interfaces](lab-001-network-interfaces.png)

## Cybersecurity Relevance

Understanding networking fundamentals is essential for:

- Network traffic monitoring
- Security incident investigation
- Vulnerability assessment
- Firewall configuration
- Network security analysis

## Assessment Result

- Score: 7/7 (100%)
- Networking fundamentals assessment: Passed
- Practical documentation: In Progress
