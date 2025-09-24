# Network Recon POC

**Author:** kartik kendulkar — 2025-09-24

Short: interface enumerate, nmap subnet SYN scan, and packet-capture proof on 192.168.202.0/24.

Key commands:

```bash
ifconfig
nmap -sS 192.168.202.0/24
sudo tcpdump -i eth0 -w capture.pcap
arp -an
```

Quick findings: 192.168.202.2 showed TCP/53 open; repeated ARP `Who has 192.168.202.2?` with no replies; SSDP M-SEARCH from 192.168.202.1
