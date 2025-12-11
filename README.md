# Task 3: Vulnerability Scan Report

## Operational Note: Encountered critical installation loops with Nessus. To adhere to the submission deadline, I pivoted to Nmap to perform the vulnerability scan. This ensures the objective was met using alternative industry-standard open-source tools. Nessus configuration is being debugged for a future update.

## 1. Objective
To perform a vulnerability assessment on the local host (127.0.0.1) using Nmap to identify open ports, services, and potential security risks.

## 2. Scan Details
* **Target:** Localhost (127.0.0.1)
* **Tool Used:** Nmap (Network Mapper) 7.9x
* **Command Executed:** `nmap --script vuln localhost`
* **Date:** 2025-12-11

## 3. Findings Summary
The scan identified **8 open ports**. While most are standard services, one critical backdoor port was detected.

* **Critical:** 1 (Port 1524)
* **High:** 1 (Port 445)
* **Info/Low:** 6 (Ports 135, 902, 912, 1001, 1042, 1043)

## 4. Critical Vulnerabilities Identified

### Vulnerability 1: Ingreslock Backdoor (Critical)
* **Port:** 1524/tcp
* **Service:** ingreslock
* **Description:** Port 1524 is historically associated with the "Ingreslock" backdoor. Its presence indicates that a service is listening on a port often used by attackers to maintain unauthorized access to a system. On a standard workstation, this port should rarely be open.
* **Remediation:** Investigate the process listening on port 1524 immediately. If it is not a known, authorized business application, terminate the process and run a full malware scan.

### Vulnerability 2: SMB Service Exposure (High)
* **Port:** 445/tcp
* **Service:** microsoft-ds
* **Description:** The SMB (Server Message Block) service is open. While the specific script `smb-vuln-ms10-054` returned "false" (patched), the exposure of SMB on a network interface increases the attack surface for ransomware and other exploits (e.g., EternalBlue).
* **Remediation:** Ensure all Windows Security Updates are installed. If file sharing is not required, disable SMBv1 and block port 445 via the firewall.

## 5. Scan Evidence
<img width="913" height="470" alt="image" src="https://github.com/user-attachments/assets/1556710c-15a0-401e-9c14-a3ebe9a3d900" />


```text
PORT      STATE SERVICE
135/tcp   open  msrpc
445/tcp   open  microsoft-ds
902/tcp   open  iss-realsecure
1524/tcp  open  ingreslock
...
