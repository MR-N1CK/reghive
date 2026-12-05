<p align="center"><img src="docs/cover.svg" alt="RegHive Windows registry research cover" width="100%"></p>

**Visual guide:** The cover is an editorial project graphic. The mapping below documents the research. A new real defensive walkthrough will be added when fresh lab footage is available.

# 🗄️ RegHive — Windows Registry Persistence & Execution Research Lab

[![Language](https://img.shields.io/badge/Language-C%23%20%7C%20PowerShell-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://learn.microsoft.com/en-us/powershell/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20%7C%20Server-00A4EF?style=for-the-badge&logo=windows&logoColor=white)](https://microsoft.com)
[![Mitre](https://img.shields.io/badge/MITRE%20ATT%26CK-T1547.001-orange?style=for-the-badge)](https://attack.mitre.org/techniques/T1547/001/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

> [!NOTE]
> **Documentation showcase.** This repository contains research notes and demonstration media. The executable components described below are not included in the public repository.

A Windows endpoint security research project and red/blue team lab exploring **Windows Registry persistence vectors**, **staged in-memory shellcode execution**, and **EDR detection telemetry**.

Demonstrates how adversaries leverage built-in Windows registry autostart locations and task mechanisms to maintain persistence across reboots, providing defensive engineers with telemetry data to build high-fidelity Sysmon and Microsoft Defender detection logic.

---

## ⚡ Key Capabilities

- 🔑 **Registry Autostart Keys:** Demonstrates injection and persistence monitoring across `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` and `RunOnce`.
- ⚙️ **Winlogon & System Hooks:** Explores logon persistence hooks, UserInit values, and Image File Execution Options (IFEO) debugger abuse.
- 💻 **C# In-Memory Shellcode Stager:** Native Win32 API invocation (`VirtualAlloc`, `CreateThread`, `WaitForSingleObject`) for staged testing of memory protection policies.
- 📜 **PowerShell Execution Stagers:** Encoded script execution demonstrating AMSI interaction and process command-line logging.
- 🛡️ **Defensive Telemetry Capture:** Compares generated Windows Event Logs (Event IDs 4688, 7045, 12/13/14 for Sysmon) against endpoint baseline configurations.

---

## 🏗️ Architecture & Execution Flow

```mermaid
flowchart TD
    subgraph Staging["Payload Staging"]
        STAGER["PowerShell Loader (loader.ps1)"]
        RUNNER["C# Shellcode Runner (run.cs)"]
    end

    subgraph Registry["Windows Registry Persistence Targets"]
        RUN["HKCU / HKLM CurrentVersion\Run"]
        RUNONCE["CurrentVersion\RunOnce"]
        IFEO["Image File Execution Options"]
        WINLOGON["Winlogon Shell & Userinit"]
    end

    subgraph Defense["Defensive Monitoring & Telemetry"]
        SYSMON["Sysmon Event ID 12/13 (Registry Event)"]
        DEFENDER["Endpoint Behavioral Engine"]
        SEC["Security Event 4688 (Process Creation)"]
    end

    STAGER --> RUN
    STAGER --> RUNONCE
    RUNNER --> IFEO
    RUNNER --> WINLOGON

    RUN -.-> SYSMON
    RUNONCE -.-> DEFENDER
    IFEO -.-> SEC
```

---

## 🎯 MITRE ATT&CK® Mapping

| Technique ID | Tactic | Description | Telemetry Source |
| :--- | :--- | :--- | :--- |
| **[T1547.001](https://attack.mitre.org/techniques/T1547/001/)** | Persistence | Registry Run Keys / Startup Folder | Sysmon Event ID 12/13 |
| **[T1546.012](https://attack.mitre.org/techniques/T1546/012/)** | Persistence | Image File Execution Options (IFEO) | Registry modification logs |
| **[T1059.001](https://attack.mitre.org/techniques/T1059/001/)** | Execution | PowerShell Execution | Event ID 4104 (Script Block) |
| **[T1055.002](https://attack.mitre.org/techniques/T1055/002/)** | Privilege Escalation | Process Injection: Portable Executable | Sysmon Event ID 8 (CreateRemoteThread) |

---

## 🔬 Lab Components

```
reghive/
├── run.cs          # C# native Win32 shellcode runner
├── run.ps1         # PowerShell automation stager
├── loader.ps1      # Registry key injection and query script
├── listner.py      # Python test TCP socket listener
├── shell.exe       # Pre-compiled lab evaluation binary
└── docs/           # Architecture diagrams and PoC assets
```

---

## 🎥 Proof of Concept & Verification

The replacement demonstration will correlate one registry event with its detection telemetry and label the lab environment, timing, and data source.

---

## ⚖️ Ethical & Educational Purpose

This lab is strictly intended for educational research and authorized defensive testing within isolated virtual lab environments. Unauthorized modification of computer registry settings on external systems is strictly prohibited by law.

**Author:** Prince Gaur ([LinkedIn](https://www.linkedin.com/in/mr-n1ck/) · [GitHub](https://github.com/Mr-N1ck))
