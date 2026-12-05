# Lab 002 — IPv4 Address Identification

## Objective

Understand IP addresses, distinguish IPv4 from IPv6, and identify IPv4 addresses using Linux commands.

## Lab Environment

- Host OS: Windows
- Virtualization: Oracle VirtualBox
- Guest OS: Kali Linux

## IP Address Fundamentals

An IP address is like a home address for a device on a network. It helps devices communicate and send data to the correct destination.

## IPv4 vs. IPv6

| Feature | IPv4 | IPv6 |
| --- | --- | --- |
| Address size | 32 bits | 128 bits |
| Format | Decimal | Hexadecimal |
| Example | 192.168.1.10 | 2001:db8::1 |

## IPv4 Address Structure

An IPv4 address contains four octets. Each octet contains 8 bits and ranges from 0 to 255.

```text
192  .  168  .   1   .  10
8 bits  8 bits  8 bits  8 bits

Total: 32 bits
```

## Practical Exercise

### Identify IPv4 Addresses

Command used:

```bash
ip -br -4 addr
```

### Command Breakdown

| Command | Description |
| --- | --- |
| ip | Network information utility |
| -br | Display brief output |
| -4 | Display IPv4 addresses only |
| addr | Display interface addresses |

## Command Comparison

| Command | Purpose |
| --- | --- |
| ip -4 addr | Detailed IPv4 information |
| ip -br -4 addr | Brief IPv4 information |

## Actual Lab Results

| Interface | Status | IPv4 Address |
| --- | --- | --- |
| lo | UNKNOWN | 127.0.0.1/8 |
| eth0 | UP | 10.0.2.15/24 |
| eth1 | UP | 10.10.1.10/24 |

## Observations and Findings

- I identified three network interfaces.
- The lo interface is used for internal communication.
- The eth0 and eth1 interfaces have private IPv4 addresses.
- Both Ethernet interfaces are in the UP state.
- The brief command makes IP addresses easier to read.

## Lab Evidence

![Lab 002 - IPv4 Address Identification](../lab-002-ip-address.png)

## Cybersecurity Relevance

IP addresses are important for:

- Network traffic analysis
- Threat intelligence
- Incident investigation
- Firewall configuration
- Network discovery
- Identifying suspicious network activity

## Assessment Result

- Score: 7/7 (100%)
- IP address fundamentals assessment: Passed

## Skills Practiced

- Linux networking commands
- IPv4 address identification
- Understanding IPv4 and IPv6
- Reading network interface information

## Conclusion

This lab focuses on understanding IP addresses and using Linux commands to identify network interface configurations.
