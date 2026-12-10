Windows Security Monitoring and Investigation Home Lab

1. Project Overview

This project documents my hands-on cybersecurity home lab, built using Oracle VirtualBox, Windows and Kali Linux.

The objective is to develop practical skills in Windows security monitoring, authentication investigation, network troubleshooting and security event analysis.

This is a personal learning project designed to strengthen my technical knowledge and prepare for an entry-level SOC Analyst / Cybersecurity Analyst role.

2. Lab Environment

Component

Technology

Virtualisation

Oracle VirtualBox

Target System

Windows 10

Testing System

Kali Linux

Network Configuration

Isolated VirtualBox Internal Network

Security Monitoring

Windows Event Viewer

Endpoint Monitoring

Microsoft Sysmon

Network Scanning

Nmap

Network Protocol

SMB

3. Completed Activities

3.1 Home Lab Configuration

Created Windows and Kali Linux virtual machines.

Configured an isolated internal network.

Established communication between the virtual machines.

Tested network connectivity using ICMP ping.

Verified communication between the Windows and Kali Linux systems.

3.2 Windows Authentication Investigation

Performed SMB authentication testing from Kali Linux to Windows.

Generated failed authentication attempts in a controlled lab environment.

Investigated Windows Security Event ID 4625.

Examined Logon Type 3 and authentication failure status codes.

Identified the source machine associated with the failed login attempts.

Successfully tested SMB authentication using a dedicated lab account.

Key finding:

Windows Security Event ID 4625 provided evidence of unsuccessful authentication attempts, including the source workstation, logon type and failure status.

3.3 Windows Security Monitoring with Sysmon

Installed and configured Sysmon on Windows.

Examined process creation events (Event ID 1).

Explored PowerShell activity and Windows event logs.

Practised identifying security-relevant activity through event analysis.

Key learning:

Sysmon provides additional endpoint activity information that can help security analysts investigate processes and suspicious system behaviour.

3.4 Network Reconnaissance with Nmap

Used Nmap from Kali Linux to scan the Windows virtual machine.

Identified open network ports, including 135, 139 and 445.

Investigated services associated with the discovered ports.

Explored SMB service exposure.

Practised basic network service discovery.

4. Tools and Technologies

Oracle VirtualBox

Windows 10

Kali Linux

Windows Event Viewer

Microsoft Sysmon

Nmap

PowerShell

SMB

5. Skills Developed

Windows Security Monitoring

Authentication Log Analysis

Network Troubleshooting

Network Reconnaissance

Security Event Investigation

Endpoint Monitoring

Basic Incident Investigation

Technical Documentation

6. Project Screenshots

The following screenshots document the practical activities completed in this home lab.

![VirtualBox Home Lab](screenshots/01-Home-Lab-Environment.png)

![Network Connectivity](screenshots/02-Network-Connectivity.png)

![Windows Event ID 4625](screenshots/03-Windows-Event-4625-Investigation.png)

![Sysmon Process Monitoring](screenshots/04-Sysmon-Process-Monitoring.png)

7. Learning Objectives and Future Improvements

This project is ongoing. I plan to expand the lab by:

Exploring additional Windows security events.

Improving endpoint monitoring and log analysis.

Practising security incident investigation.

Exploring SIEM platforms and security monitoring workflows.

Developing practical skills relevant to SOC Analyst responsibilities.

8. Project Status

Status: Ongoing

Environment: Personal cybersecurity home lab.

Purpose: Educational and practical cybersecurity skills development.

Note: All testing is performed within my own isolated virtual lab environment. This project does not represent production-system experience or a real-world security incident.
