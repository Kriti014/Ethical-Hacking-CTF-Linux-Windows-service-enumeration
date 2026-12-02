# CTF 10 — Ethical Hacking Walkthrough 
This walkthrough documents my revision and practical approach to completing **CTF 10**. It shows how I identified the target, enumerated services, investigated web and database vulnerabilities, accessed SMB shares, obtained remote access, escalated privileges, and captured the final flag.

## Virtual Machines Used

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacking machine | `192.168.59.133` |
| CTF 10 | Target machine | `192.168.59.155` |

## Methodology Overview

1. **Network discovery** — Identify the attacker and target IP addresses.
2. **Service enumeration** — Discover open ports, services, and versions.
3. **Web vulnerability scanning** — Identify web-server weaknesses and clues.
4. **SQL injection testing** — Test the web application for exploitable SQL injection.
5. **Windows service enumeration** — Enumerate users, groups, and shares.
6. **SMB share enumeration** — Access and extract files from an exposed SMB share.
7. **Remote access** — Use SSH credentials discovered during enumeration.
8. **Permission-based enumeration** — Search for writable or executable files.
9. **Privilege escalation** — Obtain root access and capture the final flag.

## 1. Network Discovery

The first step was to confirm the IP addresses of both the attacking Kali machine and the target CTF machine.

I used the following command on the Kali machine:

```bash
ip a
```

### Command Breakdown

- `ip` — A Linux networking utility used to view and manage network interfaces.
- `a` — Short for `address`; displays IP addresses assigned to network interfaces.

I then identified the local network using:

```bash
sudo arp-scan --localnet
```

### Command Breakdown

- `sudo` — Runs the command with elevated privileges.
- `arp-scan` — Sends ARP requests to discover devices on the local network.
- `--localnet` — Scans the local subnet for connected hosts.

![Network discovery showing attacker and target IP addresses](images/01-network-discovery.png)

**Figure 1 — Identifying the Kali attacker IP address using `ip a`.**

![ARP scan identifying the CTF target machine](images/02-arp-scan-target.png)

**Figure 2 — Identifying the target machine IP address using `arp-scan`.**

### Result

- **Kali attacker IP:** `192.168.59.133`
- **CTF target IP:** `192.168.59.155`

## 2. Service Enumeration

After identifying the target IP address, I performed an aggressive Nmap scan to identify open ports, running services, service versions, operating-system details, and possible scripts.

```bash
nmap -A 192.168.59.155
```

### Command Breakdown

- `nmap` — Network scanning tool used for host discovery, port scanning, and service enumeration.
- `-A` — Enables aggressive scanning, including OS detection, version detection, script scanning, and traceroute.
- `192.168.59.155` — The target machine IP address.

![Aggressive Nmap scan revealing open ports and services](images/03-nmap-aggressive-scan.png)

**Figure 3 — Aggressive Nmap scan of the CTF 10 target machine.**

### Result

The scan identified the following open services:

| Port | Service | Purpose |
|---|---|---|
| 22 | SSH | Secure remote login |
| 80 | HTTP | Web server |
| 139 | NetBIOS-SSN | Samba SMB service |
| 445 | NetBIOS-SSN | Samba SMB service |

The presence of SSH, HTTP, and SMB suggested several possible attack paths. I first investigated the web service before moving on to Windows/SMB enumeration.

## 3. Web Vulnerability Scanning

I scanned the web application using Nikto to identify common web vulnerabilities, outdated software, missing security headers, and exposed information.

```bash
nikto -host http://192.168.59.155
```

### Command Breakdown

- `nikto` — Web-server vulnerability scanner.
- `-host` — Specifies the target host or URL.
- `http://192.168.59.155` — The web service running on the target machine.

![Nikto web vulnerability scan](images/04-nikto-web-scan.png)

**Figure 4 — Nikto scan identifying Apache version details and missing security headers.**

I then visited the target website in the browser and examined the page for useful information.

![Target website hint revealing potential password](images/05-target-website-hint.png)

**Figure 5 — Target website hint that appeared to reveal the password `2026`.**

### Result

The Nikto scan revealed:

- The Apache version.
- Missing recommended security headers.
- Potential areas for further investigation.

The website also contained a hint that appeared to be a password:

```text
2026
```

I noted this value for later use during SMB and SSH enumeration.

## 4. SQL Injection Testing

Because the target had an HTTP service, I tested the web application for SQL injection using SQLmap.

```bash
sqlmap -u "http://192.168.59.155/page.php?id1=1" --batch
```

### Command Breakdown

- `sqlmap` — Automated SQL injection and database takeover tool.
- `-u` — Specifies the target URL.
- `http://192.168.59.155/page.php?id1=1` — The vulnerable-looking web page and parameter.
- `--batch` — Runs SQLmap non-interactively, automatically selecting default responses.

![SQLmap SQL injection test](images/06-sqlmap-injection-test.png)

**Figure 6 — SQLmap test against the target web application.**

### Result

The SQL injection test did not reveal any major exploitable database information. I therefore changed my approach and focused on the Windows/SMB services discovered during the Nmap scan.

## 5. Windows Service Enumeration

I used `enum4linux` to enumerate Windows/Samba services, including users, groups, shares, and policy information.

```bash
enum4linux 192.168.59.155
```

### Command Breakdown

- `enum4linux` — Tool used to enumerate information from Windows and Samba systems.
- `192.168.59.155` — Target IP address.

I used the password deduced from the website hint during this stage.

![Enum4linux enumeration revealing users](images/07-enum4linux-users.png)

**Figure 7 — Enum4linux scan revealing target users.**

![Enum4linux enumeration showing additional service information](images/08-enum4linux-services.png)

**Figure 8 — Enum4linux output showing further Windows/Samba service information.**

### Result

The enumeration revealed two potential usernames:

- `aveng`
- `wavex`

I considered using these usernames for SSH access. However, the password obtained from the website hint did not work for SSH at this point, so I continued investigating SMB shares.

## 6. SMB Share Enumeration

Next, I enumerated the SMB shares available on the target machine.

```bash
smbclient -L \\\\192.168.59.155
```

### Command Breakdown

- `smbclient` — Command-line client used to access SMB/CIFS shares.
- `-L` — Lists available SMB shares on the target.
- `\\\\192.168.59.155` — Target SMB server address.

I used the password deduced from the website hint when prompted.

![SMB share enumeration listing available shares](images/09-smbclient-share-list.png)

**Figure 9 — SMB share enumeration identifying the `wave` share.**

### Result

The scan revealed an SMB share named:

```text
wave
```

The share appeared to be associated with the user `aveng`.

I then attempted to access the share using:

```bash
smbclient //192.168.59.155/wave -U aveng
```

### Command Breakdown

- `smbclient` — SMB/CIFS client.
- `//192.168.59.155/wave` — Specifies the SMB server and share name.
- `-U aveng` — Specifies the username used to authenticate.

![Accessing the wave SMB share as aveng](images/10-smbclient-wave-access.png)

**Figure 10 — Accessing the `wave` SMB share using the `aveng` username.**

Once connected, I listed the available files:

```bash
ls
```

### Command Breakdown

- `ls` — Lists files and directories within the current SMB share.

I then downloaded the interesting files:

```bash
get FLAG.txt
get message
```

### Command Breakdown

- `get` — Downloads a file from the SMB share to the local Kali machine.
- `FLAG.txt` — File suspected to contain the first flag.
- `message` — File containing encoded information.

![SMB share files and downloaded evidence](images/11-smb-files-download.png)

**Figure 11 — Listing and downloading files from the `wave` SMB share.**

### Decoding the Flag

The downloaded message appeared to be Base64-encoded. I decoded it using:

```bash
echo "flag message" | base64 -d
```

### Command Breakdown

- `echo` — Prints the supplied text.
- `"flag message"` — The encoded content obtained from the SMB share.
- `|` — Sends the output of the first command into the next command.
- `base64` — Base64 encoding and decoding utility.
- `-d` — Decodes Base64-encoded data.

![Base64 decoding revealing credentials](images/12-base64-decoding.png)

**Figure 12 — Decoding the Base64-encoded message to reveal a username and password.**

### Result

Decoding the message revealed credentials that could be used for SSH access.

## 7. Remote Access

Since SSH was identified as open during the Nmap scan, I used the newly discovered credentials to connect as `wavex`.

```bash
ssh wavex@192.168.59.155
```

### Command Breakdown

- `ssh` — Secure Shell client used to connect to a remote machine.
- `wavex` — Target username.
- `@` — Separates the username from the host.
- `192.168.59.155` — Target IP address.

![Successful SSH access as wavex](images/13-ssh-wavex-access.png)

**Figure 13 — Successful SSH connection to the target as `wavex`.**

After gaining access, I listed the contents of the current directory:

```bash
ls
```

### Command Breakdown

- `ls` — Lists files and directories in the current location.

### Result

The files previously discovered through the SMB share were visible from the SSH session, confirming that the SMB credentials and remote access path were connected.

## 8. Permission-Based Enumeration

After gaining access as `wavex`, I searched the system for files that were writable or executable by the owner or group. These files can sometimes reveal credentials, scripts, or privilege-escalation opportunities.

```bash
find / -type f -perm -ug=rwx 2>/dev/null
```

### Command Breakdown

- `find` — Searches files and directories.
- `/` — Starts the search from the root directory.
- `-type f` — Searches only for regular files.
- `-perm -ug=rwx` — Finds files where the user or group has read, write, and execute permissions.
- `2>/dev/null` — Suppresses permission-denied error messages.

![Searching for writable or executable files](images/14-permission-enumeration.png)

**Figure 14 — Permission-based enumeration revealing interesting executable files.**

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

![Discovering credentials through file inspection](images/15-aveng-credentials-discovery.png)

**Figure 15 — Inspecting an interesting file and discovering credentials for `aveng`.**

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

![Checking sudo privileges for aveng](images/16-sudo-privilege-check.png)

**Figure 16 — Checking sudo permissions for the `aveng` user.**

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

![Root access and final flag capture](images/17-root-access-final-flag.png)

**Figure 17 — Successful root access and capture of the final flag.**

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

## Key Lessons

- Always begin with network discovery before selecting attack paths.
- Aggressive Nmap scans are useful for identifying multiple services quickly.
- Web hints can provide valuable credentials or clues.
- SQL injection should be tested, but failure should lead to a change in approach rather than stopping.
- SMB shares can expose sensitive files and encoded credentials.
- SSH access becomes significantly more valuable once valid credentials are discovered.
- Permission-based enumeration can reveal credentials or escalation paths.
- Checking `sudo -l` is an important step when attempting privilege escalation.
