# Network_Overview

## Environment
- **OS:** Debian 13.3 (VirtualBox)
- **Interface:** enp0s3
- **My IP:** 192.168.x.x/24
- **Gateway:** 192.168.x.1
- **Network Range:** 192.168.x.0/24

## Network Topology
Debian enp0s3 → Router (192.168.x.1) → Internet

## Tools Used
|     **Tool**     |              **Purpose**              |
|:-----------------|--------------------------------------:|
| ip a / hostname  | Network identification                |
| ping             | Connectivity testing                  |
| nslookup / dig   | DNS analysis                          |
| nmap             | Port scanning                         |
| tcpdump          | Traffic capture                       |
| Wireshark        | Traffic analysis                      |

## Open Ports Found
| **PORT** | **Service** | **Risk** |
|:---------|:-----------:|---------:|
| 22       | SSH         | Medium   |
| 80       | HTTP        | High     |
| 631      | IPP         | Low      |

## General observations
- dig is better for analysis and scripts because it provides more detailed information
- tcpdump allows handshake interpretation, methods, status code and more.
- With Wireshark it is possible to see DNS working in real time.
- Nmap shows open ports, which is the first step to identify vulnerabilities.
