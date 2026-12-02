# CTF 10 Ethical Hacking Walkthrough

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

![Kali attacker IP address discovery](screenshots/01-network-discovery-ip-a.png)

**Figure 1 — Using `ip a` to confirm the Kali attacker IP address.**

I then scanned the local network to identify the target machine:

```bash
sudo arp-scan --localnet
```

### Command Breakdown

- `sudo` — Runs the command with administrative privileges.
- `arp-scan` — Sends ARP requests to discover devices on the local network.
- `--localnet` — Scans the local subnet for connected hosts.

![Target machine discovery using ARP scan](screenshots/02-nmap-service-os-scan.png)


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

![Aggressive Nmap scan of CTF 10](screenshots/03-nmap-aggressive-scan.png)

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
nikto -host http://192.168.59.155
```

### Command Breakdown

- `nikto` — Web-server vulnerability scanner.
- `-host` — Specifies the target host or URL.
- `http://192.168.59.155` — Web service running on the target machine.

![Nikto web vulnerability scan](screenshots/04-nikto-web-scan.png
)

**Figure 4 — Nikto scan identifying Apache version information and missing security headers.**

I then visited the target website and examined the page for useful clues.

![Target website hint](screenshots/05-target-website-hint.png)

**Figure 5 — Target website hint revealing the password `2026`.**

### Result

The Nikto scan revealed:

- The Apache version.
- Missing recommended security headers.
- Potential areas for further investigation.

The target website contained a hint that appeared to be a password:

```text
2026
```

I noted this password for later use during SMB and SSH enumeration.

## 4. SQL Injection Testing

Since HTTP was open on the target, I tested the web application for SQL injection using SQLmap.

```bash
sqlmap -u http://192.168.59.155/page.php?id1=1 --batch
```

### Command Breakdown

- `sqlmap` — Automated SQL injection and database takeover tool.
- `-u` — Specifies the target URL.
- `http://192.168.59.155/page.php?id1=1` — Target web page and parameter being tested.
- `--batch` — Runs SQLmap non-interactively and automatically selects default responses.

![SQLmap SQL injection testing](screenshots/06-sqlmap-injection-test.png)

**Figure 6 — SQLmap test against the target web application.**

### Result

The SQL injection test did not reveal any major exploitable information. I therefore changed my approach and focused on the Windows/SMB services identified during the Nmap scan.

## 5. Windows Service Enumeration

I used `enum4linux` to enumerate Windows and Samba services, including users, groups, shares, and policy information.

```bash
enum4linux 192.168.59.155
```

### Command Breakdown

- `enum4linux` — Tool used to enumerate information from Windows and Samba systems.
- `192.168.59.155` — Target IP address.

I used the password deduced from the website hint during this stage.

![Enum4linux user enumeration](screenshots/07-enum4linux-users.png)

**Figure 7 — Enum4linux output revealing target users.**

![Additional Enum4linux enumeration](screenshots/08-enum4linux-services.png)

**Figure 8 — Additional Enum4linux output showing Windows and Samba service information.**

### Result

The enumeration revealed two potential usernames:

- `aveng`
- `wavex`

I considered using these usernames for SSH access. However, the password obtained from the website hint did not work for SSH at this point, so I continued investigating SMB shares.

## 6. SMB Share Enumeration

I enumerated the SMB shares available on the target machine.

```bash
smbclient -L \\\\192.168.59.155
```

### Command Breakdown

- `smbclient` — Command-line client used to access SMB/CIFS shares.
- `-L` — Lists available SMB shares on the target.
- `\\\\192.168.59.155` — Target SMB server address.

I used the password deduced from the website hint when prompted.

![SMB share enumeration](screenshots/09-smbclient-share-list.png)

**Figure 9 — SMB share enumeration identifying the `wave` share.**

### Result

The scan revealed an SMB share named:

```text
wave
```

The share appeared to be associated with the user `aveng`.

I then accessed the share using:

```bash
smbclient //192.168.59.155/wave -U aveng
```

### Command Breakdown

- `smbclient` — SMB/CIFS client.
- `//192.168.59.155/wave` — Specifies the SMB server and share name.
- `-U aveng` — Specifies the username used to authenticate.

![Accessing the wave SMB share](screenshots/10-smbclient-wave-access.png)

**Figure 10 — Accessing the `wave` SMB share using the `aveng` username.**

Once connected, I listed and downloaded the available files:

```bash
ls
get FLAG.txt
get message
```

### Command Breakdown

- `ls` — Lists files and directories within the current SMB share.
- `get` — Downloads a file from the SMB share to the local Kali machine.
- `FLAG.txt` — File suspected to contain the first flag.
- `message` — File containing encoded information.

I decoded the message using Base64:

```bash
echo "flag message" | base64 -d
```

### Command Breakdown

- `echo` — Prints the supplied text.
- `"flag message"` — Encoded content obtained from the SMB share.
- `|` — Sends the output of the first command into the next command.
- `base64` — Base64 encoding and decoding utility.
- `-d` — Decodes Base64-encoded data.

![SMB files and Base64 decoding](images/11-base64-decoding.png)

**Figure 11 — Listing and downloading SMB files, then decoding the Base64 message to reveal credentials.**

### Result

Decoding the message revealed a username and password that could be used for SSH access.

## 7. Remote Access

Since SSH was identified as open during the Nmap scan, I used the credentials discovered from the Base64-decoded message to connect as `wavex`.

```bash
ssh wavex@192.168.59.155
```

### Command Breakdown

- `ssh` — Secure Shell client used to connect to a remote machine.
- `wavex` — Target username.
- `@` — Separates the username from the host.
- `192.168.59.155` — Target IP address.

![SSH access as wavex](screenshots/12-ssh-wavex-access.png)

**Figure 12 — Successful SSH connection to the target as `wavex`.**

After gaining access, I listed the contents of the current directory:

```bash
ls
```

### Command Breakdown

- `ls` — Lists files and directories in the current location.

### Result

The files previously discovered through the SMB share were visible from the SSH session, confirming that the SMB access and remote-access paths were connected.

## 8. Permission-Based Enumeration

After gaining access as `wavex`, I searched the system for files that were writable or executable by the owner or group. These files can reveal credentials, scripts, or privilege-escalation opportunities.

```bash
find / -type f -perm -ug=rwx 2>/dev/null
```

### Command Breakdown

- `find` — Searches files and directories.
- `/` — Starts the search from the root directory.
- `-type f` — Searches only for regular files.
- `-perm -ug=rwx` — Finds files where the user or group has read, write, and execute permissions.
- `2>/dev/null` — Suppresses permission-denied error messages.

![Permission-based enumeration](screenshots/13-permission-enumeration.png)

**Figure 13 — Permission-based enumeration revealing `ififorget.sh` and another interesting file.**

I changed to the root directory and explored the filesystem:

```bash
cd /
ls
```

### Command Breakdown

- `cd /` — Changes the current directory to the filesystem root.
- `ls` — Lists files and directories in the current location.

I continued navigating through directories and used `cat` to inspect interesting files:

```bash
cat <interesting-file>
```

### Command Breakdown

- `cd` — Changes directory.
- `ls` — Lists directory contents.
- `cat` — Displays the contents of a file.

![Discovering aveng credentials](screenshots/14-aveng-credentials-discovery.png)

**Figure 14 — Navigating the filesystem, inspecting an interesting file, and discovering credentials for `aveng`.**

### Result

The file inspection revealed a password for the user `aveng`. I then opened a new SSH connection using those credentials:

```bash
ssh aveng@192.168.59.155
```

### Command Breakdown

- `ssh` — Secure Shell client.
- `aveng` — Newly discovered username.
- `@192.168.59.155` — Target IP address.

## 9. Successful Root Access

After successfully connecting as `aveng`, I checked the user’s sudo privileges:

```bash
sudo -l
```

### Command Breakdown

- `sudo` — Executes commands with elevated privileges.
- `-l` — Lists the commands the current user is allowed to run with sudo.

![Root access and final flag](screenshots/15-root-access-final-flag.png)

**Figure 15 — Checking sudo privileges, gaining root access, and capturing the final flag.**

### Result

The `aveng` user had sudo privileges. I used the `aveng` password to elevate privileges and gained root access.

I moved to the root directory:

```bash
cd /
```

### Command Breakdown

- `cd` — Changes directory.
- `/` — Represents the root directory.

I then located and extracted the final flag:

```bash
cat flag2.txt
```

### Command Breakdown

- `cat` — Displays file contents.
- `flag2.txt` — Final flag file.

## Root Access Success

I successfully completed CTF 10 by:

- Identifying the attacker and target IP addresses.
- Enumerating open ports and services.
- Investigating the web application and identifying a useful hint.
- Testing SQL injection without finding an exploitable path.
- Enumerating Windows/Samba users and shares.
- Accessing the `wave` SMB share and extracting encoded information.
- Decoding Base64 content to obtain SSH credentials.
- Gaining remote access as `wavex`.
- Discovering credentials for `aveng`.
- Using sudo privileges to obtain root access.
- Capturing the final flag.

**!Root Access Success!**
