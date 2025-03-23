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

