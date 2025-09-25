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
3. Use "nmap -sS 10.0.2.3" so that the tcp handshake is not completed and the target device does not log a completed handshake.<br><br>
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
