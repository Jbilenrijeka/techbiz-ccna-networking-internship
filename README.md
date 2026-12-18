# TechBiz Academy - CCNA Networking Internship Portfolio

Personal student portfolio by **Josip Bilen** - [GitHub: Jbilenrijeka](https://github.com/Jbilenrijeka)

I am documenting my practical networking study through the **CCNA Networking Internship** at TechBiz Academy. The supplied six-week programme contains 18 tasks, progressing from a small routed lab to switching, routing, network services, security, troubleshooting, automation and an enterprise-network capstone.

My goal is to develop reliable networking foundations for junior IT, networking and SOC roles: understand packet paths, configure and verify a network, troubleshoot methodically and explain findings with evidence.

This is my personal educational portfolio. It is not an official Cisco repository, employment experience, a CCNA certification or proof that the full internship is complete.

## Current progress

**Task 1 is documented** with a four-page Packet Tracer report and eight evidence figures. The task-card text supplied by me records a saved submission graded **10/10**; the [assessment note](tasks/task-01-build-ccna-lab/evidence/assessment.md) preserves the source and limits of that claim.

Tasks 2-18 are listed as the supplied programme roadmap. They will receive reports, configurations and evidence as the work is completed. A scheduled or unlocked task is not treated as finished.

## Programme and task index

| Task | Week | Topic | Portfolio status |
| --- | --- | --- | --- |
| 01 | 1 | [Build Your CCNA Lab + How Networks Actually Work](tasks/task-01-build-ccna-lab/README.md) | Documented; 10/10 reported in task-card feedback |
| 02 | 1 | IPv4 Addressing and Subnetting | Planned; no completed work documented |
| 03 | 1 | The IOS Command Line, Interfaces and Recovery | Planned; no completed work documented |
| 04 | 2 | VLANs and Access Ports | Planned; no completed work documented |
| 05 | 2 | Trunking, 802.1Q and the Native VLAN | Planned; no completed work documented |
| 06 | 2 | Spanning Tree and EtherChannel | Planned; no completed work documented |
| 07 | 3 | Static and Default Routing | Planned; no completed work documented |
| 08 | 3 | OSPFv2 Single-Area | Planned; no completed work documented |
| 09 | 3 | Inter-VLAN Routing and First-Hop Redundancy | Planned; no completed work documented |
| 10 | 4 | DHCP, DNS and NAT/PAT | Planned; no completed work documented |
| 11 | 4 | IPv6 Addressing and Dual-Stack Routing | Planned; no completed work documented |
| 12 | 4 | Access Control Lists | Planned; no completed work documented |
| 13 | 5 | Device Hardening and Layer 2 Security | Planned; no completed work documented |
| 14 | 5 | Wireless Networking | Planned; no completed work documented |
| 15 | 5 | Automation and Programmability | Planned; no completed work documented |
| 16 | 6 | Timed Troubleshooting - Fix a Network You Did Not Build | Planned; no completed work documented |
| 17 | 6 | CCNA 200-301 Exam Preparation | Planned; no completed work documented |
| 18 | 6 | CAPSTONE - Design, Build and Document a Full Enterprise Network | Planned; no completed work documented |

See the [programme roadmap](roadmap.md) for the supplied dates and planned learning sequence.

## Skills and tools evidenced so far

- Cisco Packet Tracer topology with two Cisco 1941 routers, two 2960-24TT switches and four PCs.
- IPv4 host addressing, subnet masks and default gateways across two LANs.
- Router0 routing-table interpretation, including a specific static route and the transit network.
- Local and cross-LAN ICMP tests, repeated testing after initial loss and IP-path tracing.
- Separating test observations from possible explanations, including an unverified ARP explanation for early timeouts.

Packet Tracer is the only lab platform evidenced in Task 1. GNS3 and Cisco CML appear in the supplied programme as optional alternatives; no use of them is claimed here.

## Learning approach

The programme combines practical configuration with concise reports: topology and addressing, relevant configuration or show output, connectivity checks, troubleshooting and a short reflection. I will preserve original lab evidence and qualify anything that has not been independently verified.

The task instructions specify free tools and simulated labs; physical Cisco hardware is not required. Current evidence comes from my own Packet Tracer lab. Task-specific setup and test coverage are described in each report.

## Repository guide

- [Task 1 report and walkthrough](tasks/task-01-build-ccna-lab/README.md)
- [Learning log](learning-log.md)
- [Evidence integrity manifest](evidence-manifest.json)
- [Task template](task-template.md)
- [Related SOC Analyst Internship portfolio](https://github.com/Jbilenrijeka/techbiz-soc-analyst-internship)

Each documented task uses `tasks/task-NN-topic/README.md` and an `evidence/` directory. Project files or configuration exports will be added when supplied. The Task 1 .pkt file is not included in the materials available for this publication.

Public PDF copies remove the student identifier. The Task 1 public copy also corrects the source report's internship header to CCNA Networking Internship; the lab findings and screenshots are preserved. GitHub publication is separate from Academy portal submission.
