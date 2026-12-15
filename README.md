# Endpoint Threat Detection & Security Monitoring Using Wazuh

A hands-on cybersecurity lab focused on Windows endpoint monitoring, security event analysis, File Integrity Monitoring (FIM), Security Configuration Assessment (SCA), vulnerability visibility, and basic SOC alert investigation.

> **Environment:**

Educational lab using a Windows 11 endpoint and Wazuh components deployed with Docker. No real malware was executed.

## Project Overview

This project demonstrates how a SIEM platform can collect endpoint telemetry, analyse security events, generate alerts, and support investigation.

A Wazuh Agent was installed on a Windows endpoint. The Wazuh Manager, Indexer, and Dashboard were used to collect, process, store, search, and visualise security data.

## Objectives

-   Monitor a Windows endpoint using Wazuh.
-   Collect and review Windows security events.
-   Investigate failed authentication events.
-   Configure and test File Integrity Monitoring (FIM).
-   Review Security Configuration Assessment (SCA) results.
-   Examine endpoint inventory and vulnerability information.
-   Analyse Wazuh rules and alerts.
-   Review available MITRE ATT&CK mappings.
-   Understand the Wazuh Active Response mechanism.

## Architecture

``` text
Windows 11 Endpoint
        |
   Wazuh Agent
        |
  Wazuh Manager
        |
  Wazuh Indexer
        |
  Wazuh Dashboard
```

### Components

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  Windows 11 endpoint                 System being monitored

  Wazuh Agent                         Collects endpoint telemetry and
                                      forwards events

  Wazuh Manager                       Analyses incoming events using
                                      Wazuh rules and generates alerts

  Wazuh Indexer                       Stores and indexes security data

  Wazuh Dashboard                     Provides an interface to review
                                      alerts and endpoint information
  -----------------------------------------------------------------------

## Tools and Technologies

-   Wazuh Agent, Manager, Indexer, and Dashboard
-   Docker
-   Windows 11
-   PowerShell
-   Windows Event Logs
-   MITRE ATT&CK
-   CIS Windows security benchmark

## Lab Environment Setup

### 1. Start the Wazuh server components

Docker was used to run the Wazuh server-side components:

-   Wazuh Manager
-   Wazuh Indexer
-   Wazuh Dashboard

The running containers were checked from PowerShell:

``` powershell
docker ps
```

### 2. Install and connect the Windows Agent

The Wazuh Agent was installed on the Windows endpoint and connected to the Wazuh Manager.

The agent configuration file is located at:

``` text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

The configured lab agent was displayed as:

-   Agent name: `LAPTOP`
-   Agent ID: `001`

> Replace these example identifiers if they differ in your own
> environment. Avoid publishing personal device names or other
> identifying details if you do not want them public.

## Monitoring and Investigation Activities

### 1. Windows Event Monitoring

The agent was configured to collect Windows Event Channels, including:

-   Application
-   Security
-   System

Example configuration for collecting the Security channel:

``` xml
<localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
</localfile>
```

### 2. Authentication Monitoring -- Event ID 4625

Windows Security Event IDs relevant to logon activity include:

  Event ID   Meaning
  ---------- ------------------
  4624       Successful logon
  4625       Failed logon

A failed logon event (Event ID `4625`) was generated and reviewed in the lab. The event details included information such as the target account, logon type, failure reason, and other available event fields.

The investigation workflow was:

``` text
Login attempt
     |
Authentication failure
     |
Windows Event ID 4625
     |
Wazuh Agent
     |
Wazuh Manager and rule analysis
     |
Security alert
     |
Alert review
```

This exercise demonstrated a basic authentication-monitoring and alert-review workflow.

### 3. File Integrity Monitoring (FIM)

FIM was used to observe changes to a monitored test directory:

``` text
C:\soc-fim-test
```

A test file was created and modified using PowerShell:

``` powershell
New-Item C:\soc-fim-test\test.txt
Set-Content C:\soc-fim-test\test.txt "Security test"
```

Wazuh detected file activity in the monitored location. The reviewed alert included:

-   Description: `Integrity checksum changed`
-   Rule ID: `550`
-   Rule level: `7`

FIM can report file creation, modification, deletion, and changes to file attributes or integrity information, depending on the configuration.

### 4. Security Configuration Assessment (SCA)

The Windows endpoint was assessed against a CIS Windows security benchmark.

The assessment displayed:

-   Passed checks
-   Failed checks
-   Not applicable checks

SCA results help identify configuration gaps. A failed compliance check does **not** by itself mean that the endpoint has been compromised.

### 5. Endpoint Inventory (IT Hygiene)

The Wazuh dashboard was used to review endpoint information, including:

-   Hardware
-   Installed software
-   Network information
-   Running processes
-   Windows services

This information provides context about the monitored endpoint during security review.

### 6. Vulnerability Information

The Wazuh vulnerability view was reviewed to understand how installed software and version information can be associated with known vulnerabilities and CVEs.

This activity provided exposure to vulnerability-monitoring concepts; it should not be interpreted as a full vulnerability-management programme.

### 7. MITRE ATT&CK Mapping

Wazuh alert details were reviewed for MITRE ATT&CK context.

One reviewed FIM alert displayed:

-   Technique ID: `T1565.001`
-   Technique: Stored Data Manipulation
-   Tactic: Impact

A MITRE ATT&CK mapping provides context for an alert. It does not independently prove that malicious activity occurred; the underlying event and surrounding context must also be investigated.

### 8. Wazuh Rules and Alerts

Wazuh rules analyse incoming events. When an event matches a rule, Wazuh can generate an alert.

One reviewed example was:

  Field         Value
  ------------- ----------------------------
  Rule ID       550
  Level         7
  Description   Integrity checksum changed

Alert details can include event information, agent information, rule groups, MITRE ATT&CK mappings, and compliance references where available.

### 9. Active Response -- Log Review

The following Windows Agent log was reviewed:

``` text
C:\Program Files (x86)\ossec-agent\active-response\active-responses.log
```

The observed entry referenced:

``` text
active-response/bin/restart-wazuh.exe
```

The log included execution information such as the command and module. This was used to understand where Wazuh records Active Response activity.

**Note:** Reviewing an Active Response log entry does not demonstrate that an attacker was blocked. Active Response actions depend on the configured commands and rules.

## Screenshots

The repository includes screenshots documenting the lab and dashboard observations. Recommended evidence to review includes:

1.  Wazuh dashboard overview
2.  Connected agent status
3.  Failed logon detection
4.  Windows event details
5.  File Integrity Monitoring alert
6.  Security Configuration Assessment results
7.  Endpoint hardware and software inventory
8.  Network, process, and service inventory
9.  Vulnerability information
10. MITRE ATT&CK mapping
11. Active Response log
12. Wazuh rule and alert details

Add the actual screenshot filenames below as Markdown image links if you want them displayed directly in this README. For example:

``` markdown
![Wazuh dashboard overview](screenshots/01-wazuh-overview.png)
```

Update the path and filename to match the files in your repository.

## Key Concepts Practised

-   Wazuh architecture and endpoint-agent communication
-   Windows Event Logs and authentication monitoring
-   Event IDs 4624 and 4625
-   File Integrity Monitoring and checksum changes
-   Security Configuration Assessment
-   Endpoint inventory review
-   Vulnerability-monitoring concepts
-   Wazuh rules and alert analysis
-   MITRE ATT&CK context
-   Basic SOC alert-investigation workflow
-   Active Response log review

## Project Workflow

``` text
Prepare Docker environment
          |
Start Wazuh Manager, Indexer, and Dashboard
          |
Install and connect Windows Agent
          |
Collect Windows security events
          |
Review authentication events
          |
Configure and test FIM
          |
Review SCA and endpoint inventory
          |
Review vulnerability information
          |
Analyse rules, alerts, and MITRE mappings
          |
Review Active Response log
          |
Document observations
```

## Learning Outcome

This lab provided practical exposure to endpoint security monitoring with Wazuh. It helped develop an understanding of how endpoint telemetry is collected, how security events are analysed, how alerts are generated, and how an analyst can review event details and related security context.

## Project Scope and Disclaimer

-   This project was created for educational and cybersecurity learning
    purposes in a controlled lab environment.
-   Testing was performed on systems and environments controlled for
    this lab.
-   No real malware was executed.
-   Alert and MITRE ATT&CK mappings were reviewed as investigation
    context and should not be treated as proof of compromise.

## Author

**Shenba Murugan**
Computer Science Engineering Graduate | Cybersecurity Learner

**Areas of interest:** Cybersecurity, SOC Operations, Security Monitoring, Network Security, Threat Detection, Incident Response, and Endpoint Security.
