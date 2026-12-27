
# Windows Digital Forensics & Memory Analysis

**Author:** Thomas R. Taylor Jr.  
**Institution:** University of Maryland Global Campus (UMGC)  
**Course:** CYOP 625 — Legal, Ethical, and Forensics Foundations  
**Completed:** November 2026  
**Environment:** Authorized academic forensic laboratory

## Project Overview

This project combines two digital forensic investigations involving Windows operating system artifacts and volatile process memory.

Using Autopsy and HxD, I examined forensic disk-image data, investigated user activity, identified device-related artifacts, and recovered unsaved information from the memory of a running Windows application.

## Cybersecurity Skills Demonstrated

- Digital forensics and incident response (DFIR)
- Windows operating system forensics
- Forensic disk-image examination
- Web browser artifact analysis
- User account investigation
- USB device artifact analysis
- Deleted-file examination
- Volatile memory analysis
- Hexadecimal data interpretation
- Unicode UTF-16 little-endian analysis
- Evidence correlation and validation
- Technical forensic reporting

## Tools and Technologies

| Tool or Technology | Application |
|---|---|
| Autopsy 4.18.0 | Digital forensic examination |
| HxD | Hexadecimal and process memory analysis |
| Windows | Operating system investigation environment |
| E01 disk image | Forensic evidence format |
| Windows Notepad | Controlled process memory experiment |
| UTF-16 Little Endian | Text encoding used in memory searches |
| Windows browser artifacts | User activity examination |
| USB device records | Hardware and device analysis |

## Investigation 1: Windows Operating System Forensics

### 1. Forensic Case Creation

I created a forensic case in Autopsy and examined a supplied Windows forensic disk image.

The investigation focused on system accounts, browser activity, email-related artifacts, USB device records, and file-system activity.

### 2. User Account Identification

The forensic examination identified three Windows user accounts:

- Two administrative account entries
- One guest account entry

The existence of these accounts did not independently establish that each account was used during the period examined.

### 3. Web Browser Artifact Analysis

I examined browser history and cached information to identify activity involving:

- Bing
- Google
- MSN
- Cloud storage services
- Financial information

The recovered artifacts provided insight into browsing activity but did not independently establish successful authentication or account ownership.

### 4. Email Artifact Examination

I examined browser cache and unallocated-space artifacts for email-related information.

One email address was corroborated across separate forensic artifacts.

Autopsy also reported 208 files containing email-pattern matches. These matches did not represent 208 verified email accounts.

### 5. USB Device Examination

I identified seven USB-related device records, including USB hubs and VMware virtual devices.

The findings suggested that the examined operating system was running in a virtualized environment.

No conclusive evidence established physical USB storage attachment or unauthorized data transfer.

### 6. Deleted Files and Potentially Suspicious Activity

The examination identified 2,774 deleted-file entries and an allocated archive associated with potential forensic imaging software.

The archive warranted further examination, but its presence did not establish execution, unauthorized copying, malicious activity, or a security policy violation.

## Investigation 2: Volatile Process Memory Analysis

### 1. Controlled Test Environment

I entered a custom test message into an unsaved Windows Notepad document and left the application running.

### 2. Process Identification

Using HxD's Open Main Memory feature, I selected the running notepad.exe process.

The process was identified by PID 6784 during the laboratory exercise.

### 3. Hexadecimal Memory Examination

I examined the selected process memory through hexadecimal values, memory offsets, and decoded text.

### 4. Unicode Memory Search

I searched the process memory for the test phrase:

`inside job`

The search used Unicode UTF-16 little-endian encoding.

### 5. Memory Recovery Validation

HxD located the phrase within the running Notepad process.

The result demonstrated that information entered into an unsaved document can remain recoverable from volatile process memory.

## Documented Results

| Investigation | Verified Finding |
|---|---|
| Windows user accounts | 3 accounts identified |
| USB-related artifacts | 7 device records |
| Deleted-file entries | 2,774 entries |
| Email-pattern matches | 208 files |
| Corroborated user-associated email address | 1 |
| Volatile memory examination | Unsaved test phrase recovered |

## Findings and Limitations

- User accounts and browser artifacts provide investigative leads but do not independently establish user intent.
- USB-related records do not prove that data was transferred to removable media.
- Deleted-file entries do not independently establish intentional evidence destruction.
- Recovered process memory confirms that the searched text was present in memory at the time of examination.
- No conclusive evidence of malware, process hiding, code injection, or unauthorized activity was established.

## Anti-Forensics Research

As part of the memory forensics assignment, I also researched techniques that may interfere with digital investigations, including:

- Process hiding
- Code injection
- Evidence destruction
- Memory manipulation

Volatility was discussed as a potential follow-up forensic analysis tool. It was not the tool used to perform the HxD memory-recovery exercise documented here.

## Professional Application

This project demonstrates foundational practical skills relevant to:

- Digital Forensics Analyst
- Cybersecurity Analyst
- Incident Response Analyst
- Security Operations Analyst
- Digital Evidence Examiner

## Conclusion

These investigations strengthened my ability to examine Windows artifacts, identify relevant digital evidence, investigate volatile process memory, correlate forensic findings, and distinguish verified observations from unsupported conclusions.

## References

- [Autopsy User Documentation](https://sleuthkit.org/autopsy/docs/user-docs/4.22.0/)
- [HxD Hex Editor](https://mh-nexus.de/en/hxd/)
- [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://doi.org/10.6028/NIST.SP.800-86)

## Professional Portfolio

[View my cybersecurity portfolio website](https://thomascyber3.github.io)

---

## Supporting Lab Evidence

The following screenshots provide supporting evidence
from my completed UMGC digital forensic investigations
within an authorized academic laboratory.

### 1. USB Device Artifact Investigation — Autopsy

Identified seven USB-related device records and
examined device information and associated metadata.
The records alone do not establish physical device
usage or unauthorized data transfers.

![USB Device Records](autopsy-usb-device-records.png)

### 2. Deleted File Examination — Autopsy

Identified 2,774 deleted file-system entries during
the examination of the Windows forensic disk image.

![Deleted File Entries](autopsy-deleted-file-entries.png)

### 3. Unicode Memory Search — HxD

Configured a UTF-16 little-endian text search to
locate a known test phrase within running process memory.

![Unicode Memory Search](hxd-unicode-search.png)

### 4. Volatile Memory Recovery — HxD

Successfully located the known test phrase within
process memory, demonstrating practical volatile
memory examination and hexadecimal analysis.

![Volatile Memory Recovery](hxd-volatile-memory-recovery.png)

---

All screenshots are original evidence from completed
academic laboratory exercises. Private user information
and original forensic evidence files are not distributed
through this repository.

---

These investigations were completed in authorized academic laboratory environments. Private evidence, source disk images, and personal information are not distributed through this repository.
