# NMAP with Wireshark
1. Using "nmap -sP 10.0.2.0/24" to discover all devices on my network.
<img width="1595" height="795" alt="image" src="https://github.com/user-attachments/assets/cf18c4fb-8b8c-4b0d-9cbf-9271e3587bdf" />
<br>
The Nmap -sn command (previously -sP) is used to perform a "ping scan" or "host discovery". This scan quickly determines which hosts on a network are live or "up" without performing a detailed port scan. It does this with a simple broadcast message to all 254 possible IPs on the network.  It's a fast way to map out a network and identify all the active devices.
We can ignore the 10.0.2.1 it is the IP address of the virtual NAT (Network Address Translation) device. It acts as a virtual router and DHCP server for the guest machine.
And we can ignore the 10.0.2.2 it the default gateway.
The 10.0.2.4 is my Linux IP so lets look into the 10.0.2.3.
<br>
<br>
<br>
2. Using "nmap -sT 10.0.2.3" to try completing a TCP 3 way handshake on all ports. <br><br>
<img width="1599" height="795" alt="image" src="https://github.com/user-attachments/assets/82e94887-d8c6-4d37-bf87-737d181430f1" />
<br>
On wireshark if we narrow in on port 21 which returned a response of open we can see where the tcp handshake took place.
The nmap -sT command performs a TCP connect scan.
This is one of the more basic port scanning techniques and is often used when a stealth SYN scan (-sS) isn't an option, such as when the user lacks the necessary root or administrative privileges. 
Unlike a SYN scan, a TCP connect scan completes the full, three-way TCP handshake to determine if a port is open. 
Nmap sends a SYN (synchronize) packet to the target port.
If the port is open, the target responds with a SYN/ACK (synchronize/acknowledge) packet.
Nmap then completes the connection by sending an ACK (acknowledge) packet, establishing a full TCP connection.
After the connection is established, Nmap immediately tears it down by sending a RST (reset) packet.
If the port is closed, the target responds immediately with a RST packet, and Nmap knows the port is closed. 
<br>
<br>
<br>
3. Now that we see the open ports lets see what is on them<br><br>
   <img width="216" height="66" alt="image" src="https://github.com/user-attachments/assets/59fe438b-4c10-4fee-99cf-5abd3a932204" />
<br>
When using nc 10.0.2.3 21, Netcat attempts to initiate a TCP connection to the destination IP address 10.0.2.3 on port 21.
If the connection is successful, you will likely see a service banner from the File Transfer Protocol (FTP) server listening on that port.
<br><br>
Here's a breakdown of what you can see and do after connecting:
<br><br>
What to expect:<br>
Service banner: The most immediate output is the FTP server's service banner. This is a text message sent by the server to the client that often includes the service name, version, and other details.<br>
Waiting for input: The connection will remain open, and your cursor will wait for you to input commands. Since port 21 is for control commands, you can type FTP commands directly into the terminal to interact with the server. <br><br>
What you can do:<br>
Attempt anonymous login: FTP servers are often configured to allow anonymous access. You can test this by typing the following commands:<br>
USER anonymous<br>
PASS (or your email address)<br><br>
You can issue other FTP commands to interact with the server:<br>
HELP: Displays a list of available commands.<br>
CWD [directory]: Changes the current working directory.<br>
LIST: Lists the files in the current directory. <br><br>
Potential security findings<br>
Version disclosure: The server's banner may reveal the exact version of the FTP software it's running. This can be useful to an attacker looking up known vulnerabilities for that specific version.<br>
Anonymous access: If anonymous login is successful, an attacker can access public files and potentially upload malicious ones.<br>
Plaintext credentials: Standard FTP, which uses port 21, sends login credentials in plaintext. If you were to log in with a real username and password, an attacker sniffing the network traffic could easily capture your credentials.<br>
Misconfigured directory permissions: Vulnerabilities can arise from improper permissions, allowing directory traversal to access sensitive files. <br><br><br>
4. Of course this information can be obtained easier by using the version script -sV.<br><br>
<img width="731" height="684" alt="image" src="https://github.com/user-attachments/assets/219200c1-7ef0-4f57-ab29-d59fcd75ca86" /><br>
This option tells Nmap to perform a "Service and Version detection" scan. After identifying open ports, Nmap sends probes to these ports and analyzes the responses. It then compares the responses to a database of thousands of known service signatures to determine the exact application name, version number, and sometimes the device type or operating system.
This version information is valuable for cybersecurity professionals and network administrators, as outdated software versions can indicate potential security vulnerabilities.<br><br><br>
5. Taking the version script a step further we can use the -A script "nmap -A 10.0.2.3" to gain even more information.<br><br>
<img width="741" height="734" alt="image" src="https://github.com/user-attachments/assets/b90369f6-13d5-484e-825e-97d61ea74306" /> <br>
The -A command initiates an aggressive scan, which performs a comprehensive and potentially noisy scan against a target. This command is a powerful combination of several options designed for extensive network reconnaissance. It is valuable for system administrators and security professionals who need a detailed network assessment. 
<br><br>
The -A option is an alias for the following core Nmap functions, all of which are enabled simultaneously: <br><br>
Operating System (OS) detection (-O): Attempts to determine the operating system and hardware characteristics of the target host by analyzing its network traffic patterns.<br>
Version detection (-sV): Scans open ports to identify the specific software, application name, and version number of the services running on the host.<br>
Script scanning (-sC): Runs Nmap's default set of scripts (from the Nmap Scripting Engine, or NSE) against the discovered open ports. These scripts can check for vulnerabilities, perform advanced service detection, and discover other valuable information.<br>
Traceroute (--traceroute): Maps the network path (hops) from your machine to the target host.<br><br>
The output of an aggressive scan is extensive and highly detailed, providing a comprehensive "fingerprint" of the target. A typical output will include:<br><br>
A list of open ports, along with the service name and version for each.<br>
The estimated operating system of the target.  (As seen highlighted in the figure above)<br>
Results from the default Nmap scripts, which can reveal valuable configuration details or vulnerabilities.<br>
The traceroute path to the target.<br><br><br>
3. To try and stay anonymous use "nmap -sS 10.0.2.3" so that the tcp handshake is not completed and the target device does not log a completed handshake.<br><br>
<img width="1598" height="773" alt="image" src="https://github.com/user-attachments/assets/3f5d5d57-0fa4-456d-8af8-81adf66f4ed4" />
<br>
The nmap -sS command performs a SYN scan, also known as a "stealth scan" or "half-open scan". It is a very effective and popular port scanning technique because it allows Nmap to discover open ports without completing the full TCP three-way handshake, which helps it evade detection by many basic firewalls and network logging tools.
<br><br><br>
For each port it scans, Nmap does the following:
<br><br>
   - Sends a SYN packet: Nmap sends a TCP SYN (synchronize) packet to the target port, as if it's initiating a connection.
<br><br>
  - Analyzes the response: Nmap waits for a response from the target:
<br><br>
  - Open port: If the port is open, the target replies with a SYN/ACK (synchronize-acknowledge) packet.
<br><br>
  - Closed port: If the port is closed, the target immediately sends a RST (reset) packet.
<br><br>
  - Filtered port: If no response is received, it could be due to a firewall dropping the packet, and Nmap marks the port as filtered.
Does not complete the handshake: If the port is open and Nmap receives a SYN/ACK, it immediately sends a RST packet to close the connection. This prevents the connection from being logged as a full, established connection, making it "stealthy". 
<br>
<br>
<br>
4. Take the stealth a little further by adding decoys.<br><br>
<img width="1599" height="795" alt="image" src="https://github.com/user-attachments/assets/420c6ec0-0e9c-4d46-90b0-44c1e4377775" />
The Nmap -D option is used to perform a decoy scan. Its purpose is to obscure the source of a scan by making it appear that other hosts are scanning the target simultaneously. This technique can help bypass intrusion detection systems (IDS) and make it more difficult for a target to identify the true attacker's IP address. 
The decoy scan works by sending spoofed source packets mixed with your real scanning packets to the target. On the target's end, it will see scan activity coming from multiple IP addresses, some of which are decoys and only one of which is your real machine. 
<br><br>
The command syntax involves specifying a comma-separated list of decoy IP addresses or hostnames after the -D option, followed by your target's IP address. 
<br>
<br>
<br>
5. To take a deeper dive into our target we utilize a vulnerability scan that scans for all vulnerabilities.<br><br>
<img width="1598" height="794" alt="image" src="https://github.com/user-attachments/assets/adc0403a-81d4-4068-bdb5-ba3b9db8f4bc" />
The Nmap vuln script is not a single script but a category of scripts in the Nmap Scripting Engine (NSE) used for finding known security vulnerabilities.
When you run a scan using --script vuln, Nmap executes all the individual scripts in its built-in vuln category against the target. These scripts check for specific, documented vulnerabilities. 
It then matches the running services and their versions against the vulnerable software known to each script in the vuln category.
Depending on the specific script, Nmap may perform a check that ranges from simply testing the version to running a more "intrusive" test to confirm the vulnerability.
If a script successfully confirms a vulnerability, it will report the finding in the scan output, often including the Common Vulnerabilities and Exposures (CVE) number and a link for more information. 
<br>
<br>
<br>
6. Finally put it all together utilizing the vulners script and service identification which is required with vulners, and run it in stealth with decoys.<br><br>
<img width="1599" height="796" alt="image" src="https://github.com/user-attachments/assets/5becedcf-07f2-423c-aee0-22241d73eceb" />

A more specific and powerful option for vulnerability scanning is the vulners script, which queries an extensive online database for vulnerabilities. 
Nmap first performs a port scan and identifies the services running on the open ports (-sV is a common prerequisite).
The vulners script is an even more comprehensive way to find vulnerabilities. Instead of relying on a local database of checks, it leverages an external, constantly updated API. 
Like the vuln category, this script relies on Nmap's version detection (-sV) to find the software and version numbers of services.
The vulners script takes this information and sends a query to the vulners.com API, which is an online vulnerability database. This query contains only the software names and versions, which helps preserve privacy.
The API searches its extensive, up-to-date database for known CVEs, exploits, and advisories that match the software versions found on your target.
Display results: The API sends back the vulnerability information, which Nmap then displays in your terminal. Results often include CVEs, severity scores, and links to more information. 
