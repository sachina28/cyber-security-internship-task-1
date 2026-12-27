TASK 1 – DETAILED REPORT

Scan Your Local Network for Open Ports

Internship Domain: Cyber Security
Task Number: 01
Student: Sachina Sharon

1. Objective

To identify open TCP ports on my own computer using Nmap and understand network traffic capture using Wireshark.

2. Tools Used

- Nmap
- Wireshark
- Windows 11
- Command Prompt

3. Introduction

Port scanning is a basic network security technique used to identify open ports and services running on a computer. It helps understand which network services may be accessible.

4. Procedure

Step 1: Nmap Installation

Installed Nmap on Windows and verified the installation using:

nmap --version

Step 2: Localhost Scanning

Executed the following command in Command Prompt:

nmap 127.0.0.1

Step 3: Wireshark Capture

Opened Wireshark, selected the Wi-Fi network interface, started packet capture and stopped the capture after collecting network traffic.

5. Nmap Scan Results

The localhost scan identified these open TCP ports:

Port| State| Service
135/tcp| Open| msrpc
445/tcp| Open| microsoft-ds
6646/tcp| Open| unknown

The scan also reported 997 closed TCP ports.

6. Observations

- The localhost system was reachable.
- Three open TCP ports were identified.
- Port 135 is associated with Microsoft RPC.
- Port 445 is associated with Microsoft file-sharing services.
- Port 6646 was reported as an unknown service.
- An open port does not automatically indicate a vulnerability.

7. Security Recommendations

- Keep Windows updated.
- Enable Windows Firewall.
- Disable unnecessary network services.
- Restrict access to services that are not required.
- Investigate unknown services.

8. Conclusion

This task provided practical experience in using Nmap for localhost port scanning and Wireshark for network packet capture. I learned how to identify open ports, understand associated services and recognize the importance of network security.

9. Learning Outcomes

- Learned basic Nmap commands.
- Understood open and closed TCP ports.
- Gained practical exposure to Wireshark.
- Understood basic network exposure and security recommendations.

10. Scope

The scan was performed only on my own computer using the localhost address "127.0.0.1".
