<h1 align="center">
Sinobi Ransomware
</h1>

<p align="center">
<img src="images/sinobi.png" width="100" height="100" border="10"/>
</p>

<p align="center">
Latest reported incident connected to Sinobi ransomware is the James Scott Farrin data breach on October 7, 2025 <a href=#references>[1]</a>. James Scott Farrin is a USA-based law firm, and it suffered a Sinobi attack with a reported leak size of 700GB. James Scott Farrin is one of the many victims of Sinobi – a ransomware name that began to appear in the dark web starting from early July 2025 <a href=#references>[2]</a>.
The most extensive article available about real-world deployment is provided by the eSentire’s Threat Response Unit (TRU), dated August 27, 2025 <a href=#references>[3]</a>.
</p>

## Table of Contents

[Role of the Malware](#role-of-the-malware)<br>
[Enabling Factors](#enabling-factors)<br>
[Tactics, Techniques, and Procedures](#tactics-techniques-and-procedures)<br>
[Indicators of Compromise](#indicators-of-compromise)<br>
[Indicators of Attack](#indicators-of-attack)<br>
[References](#references)<br>


## Role of the Malware

Sinobi is a data‑exfiltration and extortion ransomware operation that published stolen data on mirrored leak portals and used both Tor and Clearnet bridges for negotiation and visibility. The operator would run a mirrored leak/negotiation portal network (Tor and Clearnet bridges) and publish exfiltrated data to pressure victims into paying [[2]](#references).

The malware’s role is to execute a multi-stage ransomware attack involving intrusion, data theft, file encryption and extortion. It encrypts files with a “.SINOBI” extension using Curve-25519 Donna + AES-128-CTR [[3]](#references), drops a ransom note in a form of a “README.txt” file for negotiation, and threatens data exposure to pressure victims into payment [[4]](#references). In case of the latter not being followed through, the stolen data is published onto mirrored leak-sites.

## Enabling Factors

There are several factors that could be highlighted as leading causes enabling the Sinobi to produce the incidents. Based on the eSentire TRU’s article, the list would be as follows:

### 1. Third-party trust

Attackers leveraged valid third-party MSP credentials to access the target’s SonicWall SSL VPN [[3]](#references), suggesting that the target of Sinobi was not paying attention to any recent data breaches of the third-party services they use in the company.

### 2. Over-privileged VPN account

The Sinobi group targeted the victim by using compromised VPN credentials. These credentials, tied to an over privileged domain administrator account, enabled unauthorized access to the company’s internal network and file servers via RDP.

### 3. Insecure EDR codes

Attackers have attempted to and have successfully uninstalled endpoint detection and response (EDR) software like Carbon Black due to the victim company storing the de-registration code on an accessible file server.
Beyond the root causes highlighted from the eSentire report, it is reported that Sinobi ransomware could be distributed through infected email attachments and technical support scams, so the list of general enabling factors for a Sinobi deployment would be expanded with unpreparedness for social engineering attacks, as well as downloading untrusted pirated software and visiting torrent websites [[4]](#references). It is also reported, that Sinobi primarily targets Windows OS systems, as well as can infect connected USB devices to further spread itself [[5]](#references) – another general enabling factor for Sinobi infection would be unprotected USB flash drives.

## Tactics, Techniques, and Procedures

| **Tactic**                    | **Technique**                                                         | **Procedures**                                                                                                                            |
| ----------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Initial Access (TA0001)       | External Remote Services (T1133)                                      | VPN; CVE-2024-53704 [[6]](#references)                                                                                                                   |
| Initial Access (TA0001)       | Valid Accounts (T1078)                                                | Compromised credentials                                                                                                                   |
| Execution (TA0002)            | Command and Scripting Interpreter – Windows Command Shell (T1059.003) | Use of command-line operations to create new local admin accounts, disable services, and add users to privileged groups; launching Rclone |
| Persistence (TA0003)          | Create Account – Local Account (T1136.001)                            | Creation of new local administrator accounts                                                                                              |
| Privilege Escalation (TA0004) | Valid Accounts (T1078)                                                | Use of valid credentials to a over-privileged VPN account                                                                                 |
| Defence Evasion (TA0005)      | Impair Defences – Disable or Modify Tools (T1562.001)                 | Attempt and successful uninstallation of EDR                                                                                              |
| Credential Access (TA0006)    | OS Credential Dumping (T1003)                                         | Access of the Windows Credential Manager to extract credentials saved by the user or the system [[5]](#references)                                       |
| Credential Access (TA0006)    | Unsecured Credentials – Credentials in Files (T1552.001)              | Removal of EDR using stored de-registration codes                                                                                         |
| Discovery (TA0007)            | Peripheral Device Discovery (T1120)                                   | USB bus checking to evade detection or locate more files for encryption [[5]](#references)                                                               |
| Discovery (TA0007)            | File and Directory Discovery (T1083)                                  | File and hidden drive enumeration for the following encryption                                                                            |
| Lateral Movement (TA0008)     | Replication Through Removable Media (T1091)                           | USB bus checking to attempt to spread to other systems                                                                                    |
| Lateral Movement (TA0008)     | Remote Services – Remote Desktop Protocol (T1021.001)                 | Use of Remote Desktop Protocol [[6]](#references)                                                                                                        |
| Lateral Movement (TA0008)     | Remote Services – SMB/Windows Admin Shares                            | Use of Service Message Block protocol [[6]](#references)                                                                                                 |
| Lateral Movement (TA0008)     | Exploitation of Remote Services (T1210)                               | VPN                                                                                                                                       |
| Collection (TA0009)           | Data from Local System (T1005)                                        | File and hidden drive enumeration on the current system for the following ransom and encryption                                           |
| Collection (TA0009)           | Data from Removable Media (T1025)                                     | USB bus checking for connected media’s possible encryption                                                                                |
| Command and Control (TA0011)  | Proxy (T1090)                                                         | Use of Tor networks for Sinobi data leak sites and communication portals with victims                                                     |
| Exfiltration (TA0010)         | Exfiltration Over C2 Channel (T1041)                                  | Movement of data to Sinobi onion                                                                                                          |
| Exfiltration (TA0010)         | Exfiltration Over Web Service (T1567)                                 | Uploads to Tor DLS/files; uploads to a suspicious hosting provider                                                                        |
| Impact (TA0040)               | Data Destruction (T1485)                                              | Recycle Bin clearing; volume shadow copies deletion                                                                                       |
| Impact (TA0040)               | Data Encrypted for Impact (T1486)                                     | Curve-25519 + AES-128-CTR file encryption                                                                                                 |
| Impact (TA0040)               | Service Stop (T1489)                                                  | Killing of “sql”, “veeam”, “backup”, “exchange”, “java” and “notepad” services; killing of processes with open handles to files           |

## Indicators of Compromise

There can be outlined several IoCs of Sinobi, all in different categories.

### Immediate IoCs

- Files cannot be opened on the local system
- Files cannot be opened on a removable hard drive/USB-drive
- `.SINOBI` file extension
- `README.txt` ransom note
- Wallpaper change to a ransom note image set in the `HKCU\Control Panel\Desktop\Wallpaper` registry key [[3]](#references) 
- `Rclone.exe`


### Network IoCs

- Clearnet negotiation with `chat.sinobi.us.org`
- Leak blog negotiation with `blog.sinobi.us.org/leaks`
- Onion mirror leak portals negotiation
- `AS215540` negotiation [[3]](#references)


### Binary IoCs

- eSentire uploaded malware binaries to VirusTotal, reported high overlap with Lynx [[7]](#references)
- Surefire Cyber published hashes associated with Sinobi [[6]](#references)
- If contacted at their support email, StealthMole provides a Sinobi report with useful hashes, email addresses and Telegram channels [[2]](#references)

## Indicators of Attack

Based on the available Sinobi research, outlined TTPs and IoCs, possible Indicators of Attack are as follows:

- Authentication to VPN or remote access from unusual IPs or geolocations
- RDP sessions initiated from systems that recently authenticated via VPN or from new internal hosts
- Creation of new local administrator accounts or addition of existing accounts to privileged groups without prior notice
- Windows Credential Manager access
- Credential dumping activity
- Attempts to uninstall or stop EDR services
- Deletion of EDR agent files
- Stopping of backup, database and notepad services
- Deletion of volume shadow copies
- Large or unusual file collection activity
- Enumeration of file shares
- Enumeration of hidden drives
- Enumeration of connected USB devices
- Upload of files onto connected USB devices
- Deployment of rclone
- Use of rclone
- Mass file modifications (rename operations, deletion)
- Unexpected Recycle Bin clearing (if this user has never cleared their recycle bin before or the clearing is usually scheduled and happens out of schedule)
- Creation of a file named “README.txt” on one or multiple hosts
- Upload to Tor endpoints
- Long TLS sessions
- Suspicious ASN communication

---

## References

[1]	Breachsense. “James Scott Farrin, Data Breach on October 07, 2025.” Breachsense. Accessed: Oct. 11, 2025. [Online.] Available: https://www.breachsense.com/breaches/james-scott-farrin-data-breach 

[2]	StealthMole Intelligence Hub. “Sinobi Ransomware: Between Real Leaks and Fabricated Personas.” StealthMole. Accessed: Oct. 11, 2025. [Online.] Available: https://stealthmole-intelligence-hub.blogspot.com/2025/10/sinobi-ransomware-between-real-leaks.html 

[3]	eSentire Threat Response Unit. “Threat Actors Deploy Sinobi Ransomware via Compromised SonicWall SSL VPN Credentials.” eSentire. Accessed: Oct 11, 2025. [Online.] Available: https://www.esentire.com/blog/threat-actors-deploy-sinobi-ransomware-via-compromised-sonicwall-ssl-vpn-credentials 

[4]	T. Meskauskas. “Sinobi (.SINOBI) ransomware virus - removal and decryption options.” PCrisk. Accessed: Oct. 11, 2025. [Online]. Available: https://www.pcrisk.com/removal-guides/33328-sinobi-ransomware 

[5]	CYFIRMA Research and Advisory Team. “Weekly Intelligence Report – 11 July 2025.” CYFIRMA. Accessed: Oct. 11, 2025. [Online]. Available: https://www.cyfirma.com/news/weekly-intelligence-report-11-july-2025 

[6]	K. Baldoni. “Threat Actor Profile: Sinobi.” Surefire Cyber. Accessed: Oct. 11, 2025. [Online]. Available: https://www.surefirecyber.com/threat-actor-profile-sinobi 

[7]	VirusTotal. “File - 1b2a1e41a7f65b8d9008aa631f113cef36577e912c13f223ba8834bbefa4bd14.” VirusTotal. Accessed: Oct. 12, 2025. [Online]. Available: https://www.virustotal.com/gui/file/1b2a1e41a7f65b8d9008aa631f113cef36577e912c13f223ba8834bbefa4bd14 
