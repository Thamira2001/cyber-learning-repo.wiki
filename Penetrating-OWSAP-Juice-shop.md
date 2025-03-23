# Tools needed 

Install essential tools in kali Linux

sudo apt update && sudo apt upgrade -y
sudo apt install -y \
  nmap \          # Network scanning
  burpsuite \     # Web proxy for intercepting traffic
  sqlmap \        # SQL injection automation
  nikto \         # Web server vulnerability scanner
  metasploit-framework \  # Exploitation framework
  dirb \          # Directory brute-forcing
  gobuster \      # Faster directory brute-forcing
  hydra \         # Password cracking
  wpscan \        # WordPress scanner (not needed here, but useful generally)
  zaproxy \       # OWASP ZAP (alternative to Burp)
  curl \           # Command-line HTTP requests
  wget            # Download files

Nmap: Discovers live hosts and open ports on the network.

Burp Suite: Intercepts and manipulates HTTP requests to test for vulnerabilities like SQLi, XSS, and CSRF.

sqlmap: Automates SQL injection attacks.

Nikto: Scans for outdated software and misconfigurations.

Metasploit: Exploits known vulnerabilities (e.g., EternalBlue, but Juice Shop has custom flaws).

Dirb/Gobuster: Finds hidden directories/files on the web server.

Hydra: Brute-forces login pages (though Juice Shop has specific challenges).

## Understanding the procedure 

1. First step to penetrating an application is to identify the Juice Shop container's IP 

Run a ping sweep using nmap

nmap -sn IP/subnet

Theory:

Docker’s default bridge network uses the subnet host_IP/16.

nmap -sn sends ICMP (ping) requests to discover live hosts.

Juice Shop typically runs on port 3000, so look for open ports in the scan results.

Why?
You need the target’s IP to interact with it. Without this, you can’t proceed with attack

2. Scan for open ports 

nmap -sV -p- 172.17.0.2   # Replace with the Juice Shop IP

Theory:

-sV: Detects service versions (e.g., Apache 2.4.29).

-p-: Scans all 65535 ports (though Juice Shop uses port 3000 by default).

Open ports reveal entry points (e.g., HTTP on port 3000).

Why?
Understanding what services are running helps you plan attacks (e.g., HTTP for web exploits).


3. Web App Enumeration: Discover Hidden Directories
Step:
Use gobuster to brute-force directories on the web server:
gobuster dir -u http://172.17.0.2:openPort# -w /usr/share/wordlists/dirb/common.txt

Web App Enumeration: Discovering Hidden Directories
Directory brute-forcing is a critical step in penetration testing to uncover hidden paths, files, or endpoints in a web application. Here’s a detailed breakdown of the process, including the theory, tools, and purpose:

1. What is Directory Brute-Forcing?
Definition: Systematically guessing directory and file names on a web server using a predefined list (wordlist).

Goal: Discover unlinked or hidden resources (e.g., admin panels, backup files, API endpoints).

Why It Matters: Hidden paths often expose vulnerabilities like:

Unprotected admin interfaces (/admin).

Sensitive files (/config.php, /backup.zip).

Debugging endpoints (/debug, /console).

Legacy or deprecated functionality (/old, /archive).

![image](https://github.com/user-attachments/assets/0b60f0d8-e7d4-4729-b426-0b08f091bc25)
ls

![image](https://github.com/user-attachments/assets/3f6dcf2b-54c5-4734-a560-5329acf8cff9)


![image](https://github.com/user-attachments/assets/9e02b9be-52c0-4ee7-92b4-b49ae9217351)
