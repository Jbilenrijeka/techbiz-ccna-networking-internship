# Task 1 - Build Your CCNA Lab + How Networks Actually Work

**Author:** Josip Bilen  
**Programme:** TechBiz Academy CCNA Networking Internship, Week 1  
**Report date:** 16 December 2026  
**Evidence:** Four-page report with eight figures  
**Recorded assessment:** 10/10 in the student-supplied task-card feedback; see the [assessment note](evidence/assessment.md).

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective and lab

Build and understand a small network with two routers, two switches and four PCs. I used Cisco Packet Tracer to test communication between two IPv4 LANs through Cisco 1941 routers and 2960-24TT switches.

The observed PC names are **PC0, PC1, PC3 and PC4**. They are preserved from the actual lab rather than renamed to match the task's example.

```mermaid
flowchart TB
    subgraph A["LAN A - 192.168.10.0/24"]
      PC0["PC0 - 192.168.10.10"] --- S0["Switch0"]
      PC1["PC1 - 192.168.10.11"] --- S0
      S0 --- R0["Router0 - gateway 192.168.10.1"]
    end
    R0 ---|"Transit 10.0.0.0/30"| R1
    subgraph B["LAN B - 192.168.20.0/24"]
      R1["Router1 - gateway 192.168.20.1"] --- S1["Switch1"]
      S1 --- PC3["PC3 - 192.168.20.10"]
      S1 --- PC4["PC4 - 192.168.20.11"]
    end
```

This diagram redraws the topology shown in Figure 1. The original screenshot is preserved in the PDF.

## Device roles

- **PCs:** endpoints that originate or answer the ICMP tests.
- **Switch0 and Switch1:** connect the devices within their respective LANs at Layer 2.
- **Router0 and Router1:** forward packets between IPv4 networks according to their routing tables.
- **Default gateway:** the local router interface used by a host to reach another network.

## Host addressing

| Host | IPv4 address | Subnet mask | Default gateway |
| --- | --- | --- | --- |
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC3 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC4 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

## Routing evidence

Router0's displayed routing table shows:

- 192.168.10.0/24 directly connected on GigabitEthernet0/0.
- 10.0.0.0/30 directly connected on GigabitEthernet0/1.
- A specific static route, marked S, for 192.168.20.0/24 through next hop 10.0.0.2.
- No default route.

The report includes Router0's routing-table output. Router1's full configuration is not provided, so this portfolio does not invent a configuration transcript for it.

## Connectivity results

| Test | Replies | Loss | Reply TTL |
| --- | --- | --- | --- |
| PC0 to PC1, 192.168.10.11 | 4 / 4 | 0% | 128 |
| PC0 to PC4, first run | 2 / 4 | 50% | 126 |
| PC0 to PC4, repeat | 4 / 4 | 0% | 126 |
| PC3 to PC0 | 4 / 4 | 0% | 126 |

The first two requests to PC4 timed out. ARP resolution is a possible explanation, but it was not confirmed by the ping output. The loss did not recur on the repeat.

A separate ping from PC0 to 192.168.10.10 tested PC0's own address. It is not counted as evidence of communication with another host.

## PC1-to-PC4 path

The physical forwarding path is **PC1 -> Switch0 -> Router0 -> Router1 -> Switch1 -> PC4**.

| IP trace hop | Responding address | Device |
| --- | --- | --- |
| 1 | 192.168.10.1 | Router0, local default gateway |
| 2 | 10.0.0.2 | Router1 |
| 3 | 192.168.20.11 | PC4 |

Both PC0 and PC1 traces reached PC4 through the same two routers. The Layer 2 switches are part of the forwarding path but do not appear as IP hops. Reply TTL 126 for cross-LAN tests is consistent with the two-router path, compared with local reply TTL 128.

## What I learned and evidence limits

I practiced connecting topology, addressing, routing-table entries and observed packet paths. Repeating the test helped distinguish initial timeouts from a persistent outage.

The report demonstrates selected local and cross-LAN tests; it does not contain every pairwise ping, all device configurations, switch management addresses or independent account-creation/installation evidence. A Packet Tracer .pkt project was not supplied for this publication. No lab test was rerun during portfolio preparation.

The source report was labelled SOC Analyst Internship in its header. At the student's instruction, this work is documented under CCNA Task 1; the public PDF corrects that header and removes the student identifier while preserving the original findings and screenshots.
