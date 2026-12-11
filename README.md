# Network-Discovery-Port-Scanning
Practical Assignment 3 (Introduction to Cyber Security): Nmap 7.993 on Windows — local subnet host discovery (192.168.1.0/24), TCP SYN &amp; service scan (127.0.0.1), terminal screenshots, documentation, and final report.
01 — Nmap Installation and Setup on Windows

1. Host Environment

Operating System: Microsoft Windows (Version 10.0.19045.6466)

Nmap Version: 7.993 (i686-pc-windows-windows)

Packet Capture Driver: Npcap (installed alongside the official Nmap Windows setup)

2. Installation Steps on Windows

Download the latest Windows self-installer (nmap-7.993-setup.exe) from https://nmap.org/download.html.

Run the installer and keep Npcap checked so raw packet scanning (-sS, -O) works properly on Windows.

Open Command Prompt (preferably as Administrator) and verify the installation:

nmap --version

3. Verified Build Details

Compiled with: nmap-liblua-5.4.9, openssl-3.5.9, nmap-libssh2-1.11.1_NMAP1, nmap-libz

Available nsock engines: iocp, poll, select

02 — Nmap Scan Commands and Flags Reference1. Commands Executed in Lab:: 1. Verify Nmap version and libraries
nmap --version

 2. Discover active hosts across the local /24 subnet
nmap -sn 192.168.1.0/24

 3. Perform TCP SYN scan with service/version detection on localhost
nmap -sS -sV -T4 127.0.0.1
2. Flag BreakdownFlagNamePurpose & Behavior-snPing Scan (No Port Scan)Discovers live hosts across 192.168.1.0/24 and resolves local MAC addresses and vendors.-sSTCP SYN Stealth ScanSends SYN packets to determine open (SYN-ACK) vs. closed (RST) ports without completing the TCP handshake.-sVService & Version DetectionProbes open ports to identify running daemons (msrpc, microsoft-ds, webpush, wsdapi) and OS signatures.-T4Aggressive Timing TemplateSpeeds up scanning on reliable local networks (14.26s for localhost).

03 — Practical Scan Results and Security Analysis1. 
Subnet Host Discovery (nmap -sn 192.168.1.0/24)Execution Timestamp: 2026-12-11 11:44 +0500Summary: 256 IP addresses (8 hosts up) scanned in 14.80 secondsIP AddressStatus & LatencyMAC Address & VendorObservation192.168.1.1Up (0.017s)14:79:F3:FA:F3:90 (China Mobile Group Device)Local network router / gateway192.168.1.2Up (0.10s)D2:5F:B4:EE:02:EE (Unknown)Active LAN endpoint (randomized MAC)192.168.1.3Up (0.10s)F6:54:55:A3:DA:20 (Unknown)Active LAN endpoint192.168.1.4Up (0.10s)72:E5:46:6D:FD:B5 (Unknown)Active LAN endpoint192.168.1.6Up (0.19s)2E:CE:93:94:FD:77 (Unknown)Active LAN endpoint192.168.1.7Up8E:AB:C4:E3:18:07 (Unknown)Active LAN endpoint192.168.1.8Up (0.19s)D0:9C:AE:5E:3D:96 (vivo Mobile Communication)Connected mobile phone192.168.1.10Up (0.089s)8E:AB:C4:E3:18:07 (Unknown)Active LAN endpoint2. Localhost SYN & Service Scan (nmap -sS -sV -T4 127.0.0.1)Execution Timestamp: 2026-12-11 11:48 +0500Summary: 1 IP address (1 host up) scanned in 14.26 seconds (0.00044s latency), 996 closed tcp ports (reset)PortStateServiceVersion / DetailsSecurity Note135/tcpopenmsrpcMicrosoft Windows RPCWindows RPC Endpoint Mapper; should remain blocked from external WAN access.445/tcpopenmicrosoft-ds?Windows SMB ServiceFile/printer sharing port; ensure SMBv1 is disabled and firewall restricts external access.1001/tcpopenwebpush?Local Windows ServiceLocal push/notification listener; verify only trusted local processes bind to it.

   04 — Troubleshooting and Best Practices

   1. Common Issues on WindowsIssueCauseSolutionSYN Scan (-sS) fails with raw socket errorCommand Prompt lacks Administrator rights or Npcap is missing.Run cmd.exe as Administrator and reinstall Npcap with WinPcap API compatibility.MAC Vendor shows as (Unknown)Modern Android/iOS/Windows devices randomize MAC addresses on Wi-Fi.Expected behavior on modern networks; correlate with DHCP lease tables if needed.Service shows ? (e.g., microsoft-ds?)Service did not send an explicit version banner to default -sV probes.Use targeted NSE scripts (e.g., --script=smb-os-discovery) on authorized hosts.2. Security Best PracticesAuthorized Scope Only: Only scan systems and networks you own (127.0.0.1, local lab subnet) or have explicit written authorization to audit.Minimize Exposed Ports: Use Windows Defender Firewall to ensure ports 135/tcp, 445/tcp, and 5357/tcp are restricted to private/trusted profiles.Document Scan Evidence: Save outputs (-oN / -oA) and screenshots to track changes over time.

      Windows Nmap Lab Scan Notes

 1. nmap --version -> Verified Nmap 7.993 (i686-pc-windows-windows) with Lua 5.4.9, OpenSSL 3.5.9, and libssh2.

 2. nmap -sn 192.168.1.0/24 -> 256 IPs scanned in 14.80s; 8 live hosts identified (192.168.1.1, .2, .3, .4, .6, .7, .8, .10).

 3. nmap -sS -sV -T4 127.0.0.1 -> 1 host scanned in 14.26s; 996 closed TCP ports (reset); 4 open TCP ports (135/tcp, 445/tcp, 1001/tcp, 5357/tcp); OS: Windows.
