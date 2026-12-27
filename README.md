Task 1: Scan Your Local Network for Open Ports

Internship Task – Cybersecurity

Objective

To identify open TCP ports on my own computer using Nmap and understand basic network traffic using Wireshark.

Tools Used

- Nmap: Network scanning and port identification.
- Wireshark: Network traffic capture and analysis.
- Operating System: Windows 11.

Procedure

1. Installed Nmap on Windows.

2. Verified the installation using "nmap --version".

3. Scanned the local computer using:
   
   nmap 127.0.0.1

4. Captured network traffic using Wireshark on my Wi-Fi interface.

5. Stopped the capture and saved it for analysis.

Nmap Scan Results

The localhost scan identified the following open TCP ports:

Port| Service
135/tcp| msrpc
445/tcp| microsoft-ds
6646/tcp| unknown

The scan also reported 997 closed TCP ports.

Observations

- The localhost host was reachable.
- Three open TCP ports were identified.
- Ports 135 and 445 are associated with Windows networking services.
- Port 6646 was reported as an unknown service and requires further identification.
- An open port does not automatically mean that a system is vulnerable. Its security depends on the service, configuration and access controls.

Security Recommendations

- Disable unnecessary services.
- Keep Windows and applications updated.
- Use Windows Firewall.
- Restrict network access to services that require it.
- Investigate unknown services before deciding whether they are needed.

Conclusion

This task provided practical experience with Nmap port scanning and Wireshark packet capture. It helped me understand open ports, network services and basic network security assessment.

Learning Outcome

I learned how to verify Nmap installation, perform a localhost scan, identify open TCP ports and capture network traffic using Wireshark.

---

Note: The scan was performed on my own computer ("127.0.0.1").
