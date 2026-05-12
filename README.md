# SOC SIEM Detection Lab

## Project Overview
This project is a beginner SOC-style cybersecurity home lab built using Splunk, Windows Target-PC, Ubuntu Server, Kali Linux, and VirtualBox. The goal of the lab was to simulate a small security monitoring environment where a Windows endpoint sends logs to a Splunk SIEM server for analysis.

## Tools Used
- Splunk Enterprise
- Splunk Universal Forwarder
- Ubuntu Server
- Windows Target-PC
- Kali Linux
- VirtualBox
- Windows Event Logs

## Lab Architecture
The lab included three virtual machines:

- Splunk Server: Ubuntu VM running Splunk Enterprise
- Target-PC: Windows VM with Splunk Universal Forwarder installed
- Kali Linux: Attacker/testing VM for future traffic and detection testing

The Windows Target-PC was configured to forward logs to the Splunk server over port 9997.

## What I Configured
- Installed Splunk Enterprise on Ubuntu
- Accessed Splunk Web from the host machine
- Installed Splunk Universal Forwarder on Windows Target-PC
- Configured the forwarder to send logs to the Splunk server
- Enabled Splunk receiving on port 9997
- Verified network communication between Target-PC and Splunk
- Verified Splunk internal logs and forwarding connectivity

## Evidence / Screenshots

### Splunk Dashboard
![Splunk Dashboard](screenshots/01-splunk-dashboard.png)

### Splunk Internal Events
![Internal Events](screenshots/02-internal-events.png)

### Universal Forwarder Active Connection
![Forwarder Active](screenshots/03-forwarder-active.png)

### Port 9997 Listening on Splunk Server
![Port 9997](screenshots/04-port-9997-listening.png)

### Target-PC Ping to Splunk Server
![Ping Test](screenshots/05-ping-target-to-splunk.png)

## Key Skills Demonstrated
- SIEM setup and configuration
- Log forwarding
- Windows endpoint monitoring
- Linux server administration
- Virtual networking
- Troubleshooting connectivity issues
- Basic SOC analyst workflow

## Challenges Faced
During the lab, I ran into networking and forwarding issues between the Windows Target-PC and the Splunk server. I troubleshooted NAT/internal adapters, configured a static internal IP address, enabled port 9997, and verified connectivity using ping and Splunk forwarder commands.

## What I Learned
This project helped me understand how SIEM tools collect and analyze logs from endpoints. I also learned how Universal Forwarders communicate with Splunk indexers, how port 9997 is used for receiving data, and how important networking is in cybersecurity lab environments.

## Future Improvements
- Add Sysmon for deeper Windows telemetry
- Create Splunk dashboards
- Simulate failed login activity
- Use Kali Linux to generate network scan activity
- Build alerts for suspicious behavior
- Add Active Directory later