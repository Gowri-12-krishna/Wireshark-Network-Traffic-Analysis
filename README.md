# Network Traffic Analysis Using Wireshark

## Project Overview

This project focuses on capturing, analysing and investigating real network traffic using **Wireshark** on a Windows 11 laptop.

Two live packet captures were performed to investigate network communication across different protocol layers, identify connection patterns and understand potential security indicators.

The analysis covers TCP, TLS 1.3, QUIC (HTTP/3), DNS and HTTP traffic.

## Objectives

- Capture live network traffic using Wireshark.
- Analyse TCP three-way handshakes and connection behaviour.
- Examine TLS 1.3 handshakes and encrypted communication.
- Investigate DNS queries and responses over IPv4 and IPv6.
- Identify QUIC and HTTP/3 traffic.
- Detect TCP retransmissions, duplicate ACKs and connection resets.
- Interpret network traffic from a cybersecurity perspective.

## Tools and Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 |
| Packet Analysis Tool | Wireshark 4.6.8 |
| Capture Driver | Npcap |
| Command-line Tool | TShark |
| Capture Format | PCAPNG |
| Network Interface | Wi-Fi |

## Packet Capture Details

Two separate packet captures were performed.

| Capture | Purpose | Packets | Duration |
|---|---|---:|---:|
| Capture 1 | General web traffic and TCP/TLS analysis | 579 | 47.66 seconds |
| Capture 2 | DNS query and response analysis | 178 | 23.30 seconds |

## Key Analysis and Findings

### 1. TCP Three-Way Handshake
- Analysed SYN, SYN-ACK and ACK packets.
- Examined source and destination ports.
- Investigated sequence numbers, acknowledgement numbers and TCP flags.

### 2. TLS 1.3 Analysis
- Examined TLS Client Hello and Server Hello messages.
- Identified Server Name Indication (SNI).
- Investigated negotiated cipher suites.
- Observed encrypted application data.
- Identified HelloRetryRequest behaviour.

### 3. DNS Analysis
- Investigated A, AAAA, PTR and HTTPS DNS record types.
- Analysed DNS queries and corresponding responses.
- Examined transaction IDs, TTL values and response times.
- Investigated NXDOMAIN responses.
- Compared DNS traffic over IPv4 and IPv6.

### 4. QUIC and HTTP/3
- Identified QUIC traffic over UDP port 443.
- Examined HTTP/3 communication.
- Investigated DNS-over-HTTPS (DoH) traffic to Google Public DNS.

### 5. TCP Anomaly Investigation
- Identified TCP retransmissions.
- Examined duplicate acknowledgements and Selective Acknowledgement (SACK).
- Investigated connection resets and connection teardown.
- Distinguished normal network recovery behaviour from potentially suspicious activity.

## Wireshark Display Filters Used

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `tcp.flags.syn==1` | Identify TCP connection attempts |
| `tcp.stream eq 2` | Isolate a TCP stream |
| `tls.handshake.type==1` | Identify TLS Client Hello |
| `tls.handshake.type==2` | Identify TLS Server Hello |
| `quic` | Identify QUIC traffic |
| `dns` | Display DNS packets |
| `dns.flags.response==0` | Display DNS queries |
| `dns.flags.rcode==3` | Identify NXDOMAIN responses |
| `dns.qry.type==28` | Identify AAAA queries |
| `tcp.analysis.retransmission` | Identify retransmissions |
| `tcp.analysis.duplicate_ack` | Identify duplicate ACKs |
| `tcp.flags.reset==1` | Identify TCP resets |
| `tcp.flags.fin==1` | Identify connection termination |

## Security Observations

The investigation did not identify evidence of malicious activity in either capture.

Key observations:

- All 12 observed TLS sessions negotiated TLS 1.3.
- Encrypted application data could not be directly inspected.
- DNS-over-HTTPS over QUIC demonstrated how encrypted DNS can hide queries from ordinary DNS filters.
- TCP retransmissions and duplicate ACKs were investigated and interpreted in context.
- Network metadata such as destination IP addresses, ports, hostnames and traffic timing remained observable.

## Project Screenshots

The `Screenshots` folder contains selected Wireshark evidence demonstrating:

- TCP connection establishment.
- TCP packet-level analysis.
- TLS 1.3 communication.
- DNS query and response analysis.
- IPv6 DNS investigation.

## Key Learning Outcomes

- Practical network packet capture and analysis.
- Understanding TCP/IP communication.
- Analysing TLS 1.3 and encrypted network traffic.
- Investigating DNS and QUIC protocols.
- Identifying and interpreting TCP anomalies.
- Applying network analysis techniques to basic security investigations.

## Project Report

For detailed methodology, packet-level observations, analysis tables and supporting screenshots, refer to:

**Wireshark_Project_Report.pdf**

## Conclusion

This project provided practical experience in network traffic analysis using Wireshark. It demonstrated how different protocols communicate, how encrypted traffic behaves and how network anomalies can be investigated.

The project strengthened my foundational knowledge of network protocols, packet analysis and cybersecurity monitoring.

---

**Author:** Gowri Krishna B M  
**Project:** Network Traffic Analysis Using Wireshark
