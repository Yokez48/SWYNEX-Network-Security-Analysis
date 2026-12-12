# Network Security Analysis

## Project Overview
A defensive cybersecurity project focused on capturing and analyzing network traffic, identifying common protocols, evaluating potential security risks, and detecting simulated network reconnaissance in a controlled laboratory environment.

## Tools Used
- Kali Linux
- Wireshark
- Nmap
- Linux terminal utilities

## Analysis Performed
- Network traffic capture and baseline analysis
- TCP three-way handshake analysis
- DNS query and response analysis
- HTTP plaintext communication analysis
- HTTPS/TLS encrypted traffic analysis
- ARP and ICMP traffic analysis
- Port scanning detection
- Suspicious TCP reset traffic analysis
- Security risk assessment and mitigation recommendations

## Key Findings
- Captured 6,414 packets in the initial traffic capture with zero reported packet drops.
- Identified plaintext DNS and HTTP communication and compared it with encrypted TLS traffic.
- Observed normal TCP, ARP and ICMP communication.
- Detected 100 TCP SYN requests and 100 TCP reset responses during an authorized localhost port scan.

## Project Report
[View the Network Security Analysis Report](Network%20Security%20Analysis.pdf)

The report includes nine evidence screenshots, methodology, findings, security risks and recommended mitigation measures. Findings are based on screenshot evidence rather than independent reanalysis of raw packet captures.

## Ethical Disclaimer
All testing was conducted using personal lab traffic and authorized localhost scanning for educational and defensive security purposes. Simulated reconnaissance does not represent a confirmed malicious attack.

## Author
Yadukrishna S S
