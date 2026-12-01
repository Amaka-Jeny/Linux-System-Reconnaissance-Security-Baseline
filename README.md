 Linux System Reconnaissance & Security Baseline Assessment

 1. Project Overview

This project focuses on conducting a basic Linux system reconnaissance and security baseline assessment using Kali Linux in a VirtualBox environment.

The practical simulates the responsibilities of a Junior Security Operations Centre (SOC) Analyst tasked with investigating a Linux endpoint to understand its system configuration, resource utilisation, network interfaces, user accounts, file permissions, and running processes.

The objective is to establish an understanding of the endpoint's current state, identify potential security concerns, and document observations that may require further investigation.

 2. Project Objectives

The objectives of this exercise were to:

- Identify the operating system, kernel version, and system hostname.
- Examine the currently logged-in user account.
- Inspect files, directories, and their permissions.
- Assess disk space and memory utilisation.
- Examine system uptime and resource usage.
- Identify network interfaces and IP configurations.
- Review network routing information.
- Identify listening ports and associated services.
- Examine running processes.
- Document system observations and potential security concerns.

 3. Tools and Environment

 Component - Description 

 Operating System - Kali Linux 
 Virtualisation Platform - Oracle VirtualBox 
 Interface - Linux Terminal 
 Assessment Type - System Reconnaissance 
 Security Focus - Endpoint Visibility and Baseline Assessment 

 4. Methodology

The assessment was performed using Linux command-line utilities to collect information about the system.

The process involved:

1. System identification and information gathering.
2. User and directory inspection.
3. System resource assessment.
4. Network configuration inspection.
5. Listening port and process investigation.
6. Documentation of observations and potential security concerns.

5. Commands Executed and Their Functions

 A. System Information and Identification

 Command  -  Function 

 `whoami` - Identifies the currently logged-in user. 
 
 `hostname` - Displays the system hostname. 
 
 `uname -a` - Displays kernel and system information. 
 
 `cat /etc/os-release` - Displays Linux distribution information.
 
 `pwd` - Displays the current working directory. 

B. File and Directory Inspection

 Command - Function 

 `ls -la`- Lists files and directories, including hidden files, with permissions and ownership information.

C. System Resource Monitoring

 Command - Function 

`df -h`- Displays disk space utilisation.

`free -h` - Displays memory utilisation. 

`uptime` - Displays system uptime and load averages.

D. Network Inspection

 Command - Function

`ip a` - Displays network interfaces and assigned IP addresses. 
`ip route` - Displays the system's routing table. 
`ss -tulnp`- Displays listening TCP/UDP sockets and associated processes where permissions allow. 

 E. Process Investigation

 Command - Function 

 `ps aux`- Displays running processes, their users, resource usage, and process identifiers. 

 F. User Account Management

During the practical, I created an additional Linux user account named `Jennylove` and granted the account administrative privileges.

The following commands were used:

 Command - Function 
 
 `sudo adduser Jennylove` - Creates a new Linux user account.
 
 `sudo usermod -aG sudo Jennylove` - Adds Jennylove to the sudo group, granting administrative privileges. 
 
 `id Jennylove` - Displays the user's UID, GID, and group memberships.
 
 `groups Jennylove` - Displays the groups associated with the user. 
 
 `getent passwd Jennylove` - Retrieves the user's account information. 

Security relevance:

Creating user accounts and assigning administrative privileges demonstrates the importance of access control and privilege management.

Administrative access should be restricted to authorised users and granted according to the principle of least privilege.

 6. Security Relevance

The commands executed during this assessment provide useful visibility into different aspects of endpoint security.

- System identification: Helps establish the operating system and kernel version, which can support patch management and vulnerability assessment.
- User inspection: Helps identify the active user account and understand account ownership.
- File permissions: Helps identify potentially excessive or inappropriate access permissions.
- Resource monitoring: Helps identify unusual disk or memory consumption that may require investigation.
- Network inspection: Helps identify network interfaces, routing configurations, and exposed listening services.
- Process investigation: Helps establish which processes are running and identify unfamiliar activity for further analysis.

7. Evidence and Screenshots

Screenshots of the commands executed and their corresponding outputs are available in the `screenshots` folder.

The screenshots provide evidence of the practical activities performed during the assessment.

8. Key Learning Outcomes

Through this practical exercise, I developed hands-on experience in:

- Navigating the Kali Linux command-line environment.
- Gathering Linux system information.
- Understanding basic Linux user and file permission structures.
- Monitoring system resources.
- Inspecting network interfaces and routing configurations.
- Identifying listening ports and running processes.
- Applying basic endpoint reconnaissance techniques.
- Documenting technical activities and security observations.

 9. Conclusion

This exercise provided practical exposure to Linux system reconnaissance and basic endpoint security assessment.

It reinforced the importance of understanding system configurations, monitoring network activity, reviewing running processes, and establishing a security baseline before conducting deeper security investigations.

The knowledge gained from this exercise provides a foundation for further learning in Security Operations Centre (SOC) analysis, endpoint monitoring, incident investigation, and IT risk assessment.

10. Disclaimer

This assessment was conducted in a controlled personal Kali Linux virtual machine environment for educational and practical learning purposes.
