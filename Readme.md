# CTF 10  Ethical Hacking Walkthrough

**Author:** Kriti Bhatia  
**Student Number:** 32146164  
**Purpose:** Ethical hacking portfolio and revision walkthrough demonstrating network discovery, service enumeration, web vulnerability scanning, SQL injection testing, SMB enumeration, remote access, privilege escalation, and root-flag capture.

## Virtual Machines Used

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacking machine | `192.168.59.133` |
| CTF 10 | Target machine | `192.168.59.155` |

## Walkthrough Steps

1. Network Discovery  
2. Service Enumeration  
3. Web Vulnerability Scanning  
4. SQL Injection Testing  
5. Windows Service Enumeration  
6. SMB Share Enumeration  
7. Remote Access  
8. Permission-Based Enumeration  
9. Successful Root Access  

## 1. Network Discovery

I began by confirming the IP addresses of both the attacking Kali machine and the target CTF 10 machine.

I used the following command to check the Kali machine’s network configuration:

```bash
ip a
```

### Command Breakdown

- `ip` — Linux networking command used to view and manage network interfaces.
- `a` — Short for `address`; displays IP addresses assigned to network interfaces.

![Kali attacker IP address discovery](images/01-network-discovery-ip-a.png)

**Figure 1 — Using `ip a` to confirm the Kali attacker IP address.**

I then scanned the local network to identify the target machine:

```bash
sudo arp-scan --localnet
```

### Command Breakdown

- `sudo` — Runs the command with administrative privileges.
- `arp-scan` — Sends ARP requests to discover devices on the local network.
- `--localnet` — Scans the local subnet for connected hosts.

![Target machine discovery using ARP scan](images/02-network-discovery-arp-scan.png)

**Figure 2 — Using `arp-scan --localnet` to identify the CTF 10 target machine.**

### Result

- **Kali attacker IP:** `192.168.59.133`
- **CTF target IP:** `192.168.59.155`

## 2. Service Enumeration

After identifying the target IP address, I conducted an aggressive Nmap scan to identify open ports, running services, service versions, and possible attack surfaces.

```bash
nmap -A 192.168.59.155
```

### Command Breakdown

- `nmap` — Network scanning tool used for host discovery, port scanning, and service enumeration.
- `-A` — Enables aggressive scanning, including service version detection, operating-system detection, script scanning, and traceroute.
- `192.168.59.155` — Target machine IP address.

![Aggressive Nmap scan of CTF 10](images/03-nmap-aggressive-scan.png)

**Figure 3 — Aggressive Nmap scan identifying open ports and services.**

### Result

The scan revealed the following open services:

| Port | Service | Purpose |
|---|---|---|
| 22 | SSH | Secure remote login |
| 80 | HTTP | Web server |
| 139 | NetBIOS-SSN | Samba SMB service |
| 445 | NetBIOS-SSN | Samba SMB service |

The presence of SSH, HTTP, and SMB indicated several possible paths for further enumeration.

## 3. Web Vulnerability Scanning

I scanned the target web application using Nikto to identify web vulnerabilities, server information, and missing security headers.

```bash
