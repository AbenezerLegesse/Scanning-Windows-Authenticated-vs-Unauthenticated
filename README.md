# Tenable Vulnerability Management – Tutorial Lab (Completed)

## Overview
This lab demonstrates the use of **Tenable Vulnerability Management** to perform and compare **unauthenticated** and **authenticated** vulnerability scans against a Windows 11 virtual machine hosted in Azure. The objective was to understand scan configuration, access requirements, scan results, and differences in visibility between scan types.

---

## Lab Steps Completed

### Lab Diagram
Reviewed the Cyber Range lab diagram to understand the environment layout, including:
- Internal Tenable scan engine  
- subnet  
- VM connectivity within the lab environment  

---

### Create a Windows 11 Pro Virtual Machine
Created a **Windows 11 Pro virtual machine** in Azure using:
- Assigned resource group  
- Cyber Range virtual network and subnet  

Configured a local administrator username and password for authenticated scanning.

<img width="1445" height="256" alt="Screenshot 2026-02-23 at 2 28 22 PM" src="https://github.com/user-attachments/assets/6d68f014-e83a-413e-9c0c-ac9a9d58d4d2" />


### Log into the VM
Successfully logged into the Windows 11 VM using **Azure Bastion** and verified OS access.

<img width="1715" height="1301" alt="Screenshot 2026-02-23 at 2 42 59 PM" src="https://github.com/user-attachments/assets/7e01e2e0-ead9-44ba-8e4b-b45533e8b3c9" />


### Disable Windows Firewall
Disabled **Windows Defender Firewall** for:
- Domain profile  
- Private profile  
- Public profile  

This ensured scan traffic was not blocked during vulnerability assessments.

<img width="1040" height="777" alt="Screenshot 2026-02-23 at 2 47 32 PM" src="https://github.com/user-attachments/assets/8a0d7f75-a239-43a5-9663-423554710794" />
<img width="1702" height="1283" alt="Screenshot 2026-02-23 at 2 47 49 PM" src="https://github.com/user-attachments/assets/1976ede1-ec0a-4cf0-b7c7-e3063af6205b" />


### Network Security Group (NSG) Configuration
- Confirmed the **range-wide NSG** attached to the Cyber Range subnet (not modifiable).
- Attached a **VM/NIC-specific NSG** to the virtual machine.
- Created an inbound rule allowing traffic from the **Tenable internal scan engine (10.0.0.8)**.
- Allowed broad inbound access for lab purposes to avoid connectivity issues.

<img width="1376" height="464" alt="Screenshot 2026-02-23 at 3 16 30 PM" src="https://github.com/user-attachments/assets/872af111-62c5-4d30-a5b9-b3bfa02e0f71" />


### Log into Tenable
Logged into the **Tenable Vulnerability Management** portal and focused on hands-on usage rather than a deep UI review.

<img width="1701" height="1249" alt="Screenshot 2026-02-23 at 2 26 47 PM" src="https://github.com/user-attachments/assets/3927c4fa-dee7-405c-8ad4-4d7f2d5e38ed" />


### Create a Basic Network Scan
Created a **Basic Network Scan** in Tenable.

## Scan Configuration

### Basic Settings
- **Name:** Windows 11 Test  
- **Scanner Type:** Internal Scanner  
- **Scanner:** LOCAL-SCAN-ENGINE-01  
- **Targets:** VM private IP address 

<img width="1714" height="1196" alt="Screenshot 2026-02-23 at 3 23 46 PM" src="https://github.com/user-attachments/assets/1a7f6984-a46a-417d-89ae-f2c0470fd022" />


### Discovery Settings
- Scan Type: Custom  
- Ping the remote host: Enabled  
- Use fast network discovery: Enabled  

<img width="1716" height="1032" alt="Screenshot 2026-02-23 at 3 24 25 PM" src="https://github.com/user-attachments/assets/47e3a08f-5b0c-4288-94a1-bb3b02a69c0a" />


## Unauthenticated Scan

- Ran the scan **without credentials**
- Exported results as a **PDF Executive Summary**
- Recorded scan duration
- Reviewed vulnerabilities and **CVSS scores**
<img width="1707" height="261" alt="Screenshot 2026-02-23 at 3 25 43 PM" src="https://github.com/user-attachments/assets/bd9ae01b-9596-4257-bb8c-e63d78f89a58" />

**Observation:**  
The unauthenticated scan completed faster and returned fewer findings.

<img width="1700" height="686" alt="Screenshot 2026-02-23 at 3 36 04 PM" src="https://github.com/user-attachments/assets/c4b8d161-b3c4-428a-94c1-cda80d133ae6" />


## Edit Scan and Add Credentials

Edited the same scan and added valid **Windows VM credentials**:
<img width="1697" height="268" alt="Screenshot 2026-02-23 at 3 38 28 PM" src="https://github.com/user-attachments/assets/6c8afe45-c842-4795-8eb6-20cb1b800009" />

- Username and password of the local administrator account
<img width="1704" height="842" alt="Screenshot 2026-02-23 at 3 40 36 PM" src="https://github.com/user-attachments/assets/36b66c7e-d657-4616-a28c-7e99a5a96e40" />

### PowerShell Configuration (Required)
Before rerunning the scan, executed the following command **as Administrator** on the VM to enable remote administrative access:

powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
-Name "LocalAccountTokenFilterPolicy" -Value 1 -Type DWord -Force


<img width="1196" height="347" alt="Screenshot 2026-02-23 at 4 10 49 PM" src="https://github.com/user-attachments/assets/9543e1f2-d2e5-4a56-aef7-a24f59181822" />

## Authenticated Scan

After applying the PowerShell configuration and saving the credentials in Tenable, I reran the scan using the same scan configuration.

- The scan was executed with valid Windows credentials
- Results were exported as a PDF executive summary
- Scan duration was recorded for comparison
<img width="1701" height="257" alt="Screenshot 2026-02-23 at 4 35 55 PM" src="https://github.com/user-attachments/assets/eebfa62f-ca10-48b8-b1ec-51f1fa75d8c8" />

**Result:**  
The authenticated scan took longer to complete and identified additional vulnerabilities, including **high-severity findings**, due to deeper system-level visibility.

## Scan Results Comparison

### Vulnerability Count
- **Unauthenticated Scan:** Fewer findings  
- **Authenticated Scan:** More findings, including high-severity vulnerabilities  

### Scan Duration
- **Unauthenticated Scan:** ~9 minutes  
- **Authenticated Scan:** ~20 minutes  

### Reason for Difference
The authenticated scan was able to log into the operating system using valid credentials, allowing Tenable to inspect:
- Registry settings  
- Installed software  
- Missing patches  
- System configuration  

In contrast, the unauthenticated scan was limited to externally visible services and network-level checks.


## Scan History Review

Reviewed the **Scan History** within the Tenable portal and confirmed:
- Both unauthenticated and authenticated scans were recorded
- Each scan showed different durations and vulnerability counts
- Historical scans can be used to track security posture changes over time

<img width="680" height="728" alt="Screenshot 2026-02-23 at 4 42 24 PM" src="https://github.com/user-attachments/assets/b485fe0d-5fcb-46af-bd45-5a1dd10a12c1" />

<img width="864" height="875" alt="Screenshot 2026-02-23 at 4 42 51 PM" src="https://github.com/user-attachments/assets/45842488-d8c1-4c57-be75-9325a00c7114" />

## Conclusion

This lab demonstrated the critical importance of **authenticated vulnerability scanning**. By providing valid credentials, Tenable was able to perform deeper analysis and identify a broader range of vulnerabilities, making authenticated scans far more effective for enterprise security assessments.

