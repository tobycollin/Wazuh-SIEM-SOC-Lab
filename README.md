 # Wazuh-SIEM-SOC-Lab
## Project Overview
This project documents the deployment and configuration of a Wazuh Security Information and Event Management (SIEM) environment for hands-on Security Operations Center (SOC) training.

The lab focuses on endpoint security monitoring, log collection, threat detection, security event analysis and incident investigation

## Project Objectives
- Deploy and configure Wazuh SIEM.
- Integrate Windows and Linux endpoints.
- Collect and analyze security event logs.
- Configure Windows Sysmon for enhanced monitoring.
- Investigate failed authentication attempts.
- Develop custom security detection rules.
- Practice SOC alert triage and incident investigation.

## Lab Environment

| Component  |  Technology |
--------------|---------------|
| SIEM Platform | Wazuh     |
| SIEM Server  | Ubuntu Server |
| Virtualization | VMware |
| Windows Endpoint | Windows 10 |
| Linux Endpoint | Ubuntu Linux Endpoint |
| Endpoint Monitoring | Wazuh Agent |
| Windows Telemetry | Sysmon |
| Log Analysis | Wazuh Dashboard |

## Implementation

The project documentation will cover the following:

### Phase 1: Wazuh Server Deployment and Verification
### Wazuh Manager Service Verification
After deploying the Wazuh manager on Ubuntu, I verified that the service was running successfully.

**Command executed:**
```bash
sudo systemctl status wazuh-manager
```
***Verification Results:**
- Wazuh Manager service was active and running.
- The service was enabled.
- Wazuh analysis engine processes were running.
- Wazuh log collector processes were running.
- Wazuh API processes were running.
  
**Evidence:**

![Wazuh Manager Service Status](Screenshots/wazuh-manager-status.png)

**Security Relevance:**

The Wazuh Manager is responsible for processing security events collected from monitored endpoints and evaluating them against configured detection rules. 
Verifying its operational status is an important step in maintaining a functional SIEM environment.

---

### 1.2 Wazuh Indexer Verification 
The Wazuh Indexer provides the storage and indexing capabilities required to search and analyze security event data.

**Command Executed:**
```bash
sudo systemctl status wazuh-indexer
```

**Verification Results:**
- The Wazuh Indexer service was active and running.
- The service was enabled to start automatically.
- The Java-based indexing process was running.
- The service reported a successful startup.
- Java/OpenSearch deprecation warnings were observed, but the service remained active.

**Screenshot Evidence:**

![Wazuh Indexer Service Status](Screenshots/wazuh-indexer-status.png)

**Security Relevance:**
The Wazuh Indexer stores and indexes security information generated with the SIEM environment. This allows the efficient search of historical events, investigation suspicious activity, and a performance of security analysis.

---

### 1.3 Wazuh Dashboard Verification
The Wazuh dashboard provides the graphical interface used to monitor security events, analyze alerts, and investigate endpoint activity.

**Command Executed:**
```bash
sudo systemctl status wazuh-dashboard
```

**Verification Results:**
- The Wazuh Dashboard service was active and running.
- The service was enabled to start automatically.
- The Node.js dashboard process was running.
- Dashboard logs displayed successful HTTP responses with status code 200.

**Sreenshot Evidence:**

![Wazuh Dashboard Service Status](Screenshots/wazuh-dashboard-status.png)

**Security Relevance:**
The Wazuh Dashboard provides a centralized interface for security monitoring and investigation. It allows the review of security alerts, observation of endpoint activities and visualization of security information collected across the monitored environment.

---

### 1.4 Ifrastructure Verification Summary
The operational status of the three core Wazuh SIEM  components was verified using the `systemctl` utility.
| Component | Operating System | Service Status |
|-----------|------------------|----------------|
|Wazuh Manager | Ubuntu Server | Active (running) |
|Wazuh Indexer | Ubuntu Server | Active (running) |
|Wazuh Dashboard | Ubuntu Server | Active (running) |

**Outcome:**
All three core Wazuh services were confirmed to be running during verification.
This establishes the Operational foundation for subsequent endpoint integration, security event collection, threat detection and incident investigation activities.

**Note:** Service-level verification does not independently confirm indexer cluster health, agent connectivity or end to end event ingestion. These capabilities will be validated in subsequent project phases.

---


### Phase 2: Endpoint Integration and Verification
### Overview
The second phase of this project focused on deploying and verifying Wazuh agents on Windows 10 and Ubuntu Linux virtual machines hosted within a VMware environment.
The objective was to integrate multiple endpoints into the centralized Wazuh Security Information and Event Management (SIEM) infrastructure.
Wazuh agents are responsible for collecting endpoint security telemetry and forwarding relevant information to the Wazuh Manager for analysis, monitoring and threat detection.
Two operating systems were integrated into the SIEM environment:
- Windows 10: Windows security monitoring and event collection.
- Ubuntu Linux: Linux system monitoring and security log collection.
---
### 2.1 Windows 10 Wazuh Agent Deployment
### Objective 
Deploy and configure the Wazuh agent on a windows 10 virtual machine to enable centralized endpoint security monitoring.
### Implementation 
The Windows 10 endpoint was deployed within VMware and configured to communicate with the centralized Wazuh Manager.
The implementation involved:

1. Installing the Wazuh agent on the Windows 10 endpoint.
2. Configuring the Wazuh Manager IP address.
3. Starting the Wazuh agent service.
4. Verifying the agent's operational status.
5. Preparing the endpoint for centralized security event collection.

### Agent Service Verification
Windows Powershell was used to verify that the Wazuh agent service was operational.
**Command Executed:**
```bash
Get-Service -Name WazuhSvc
```
  
   The Running status confirms that the Wazuh agent service is operational on the Windows 10 endpoint.

   #### Screenshot Evidence
![Windows 10 Wazuh Agent Verification](Screenshots/windows-wazuh-agent-status.png)

#### Security Relevance
Deploying the Wazuh agent on a Windows endpoint provides the foundation for:
- Monitoring Windows authentication events.
- Detecting suspicious login attempts.
- Monitoring user account activities.
- Collecting Windows security event logs.
- Identifying potential end point security threats.
- Supporting security incident investigations.
This integration enables Windows endpoint telemetry to be collected and analyzed through the centralized SIEM infrastructure.
---

### 2.2 Ubuntu Linux Wazuh Agent Deployment 
#### Objective
Deploy and configure the Wazuh agent on an Ubuntu Linux virtual machine to enable centralized monitoring of Linux system activities.

#### Implementation 
The Ubuntu Linux endpoint was deployed within VMware and configured to communicate with the Wazuh Manager.
The implementation involved:
1. Installing the Wazuh agent on the Ubuntu endpoint.
2. Configuring the Wazuh Manager connection.
3. Starting the Wazuh agent service.
4. Verifying the operational status of the agent.
5. Preparing the Linux endpoint for centralized security monitoring.

#### Agent Service Verification
The Linux system service manager was used to verify the Wazuh agent.

**Command Executed:**
```bash
sudo systemctl status wazuh-agent
```

#### Expected Verification Result:
         Active: active (running)
         
The active (running) status confirms that the Wazuh agent service is operational on the Ubuntu Linux endpoint. 

#### Screenshot Evidence
![Ubuntu Wazuh Agent Verification](Screenshots/ubuntu-wazuh-agent-status.png)

The Ubuntu Linux terminal displaying the operational status of the Wazuh agent was logged in through SSH on the host machine.

#### Security Relevance 
Deploying the Wazuh agent on a Linux endpoint provides the foundation for:
- Monitoring Linux authentication events.
- Detecting suspicious SSH login attempts.
- Monitoring system security logs.
- Identifying unauthorized system modifications.
- Collecting Linux security telemetry.
- Supporting threat detection and incident investigation.
This integration extends centralized security monitoring across multiple operating systems.
---

### 2.3 Endpoint Integration Architecture
#### Overview
The Wazuh SIEM infrastructure consists of a centralized Wazuh Server and two monitored endpoints.
The Wazuh Server contains three primary components:
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
The Windows 10 and Ubuntu Linux endpoints communicates with the Wazuh Manager through their installed Wazuh agents.
#### Architecture
      +------------------------------------------------------------------------+
      |                          WAZUH  SERVER                                 |
      |------------------------------------------------------------------------|
      |  Wazuh Manager                                                         |
      |  Wazuh Indexer                                                         |
      |  Wazuh Dashboard                                                       |
      +------------------------------------------------------------------------|
                                   ^
                                   |
                         Agent Communication
                                   |
                        +----------+-----------+
                        |                      |
                        |                      |
              +-----------------+       +---------------+
              | Windows 10      |       | Ubuntu Linux  |
              | Endpoint        |       |               |
              |-----------------|       |---------------|
              | Wazuh Agent     |       | Wazuh Agent   |
              +-----------------+       +---------------+

### 2.4 Agent Connectivity Verification
#### Objective 
Verify successful communication between the Windows 10 and Ubuntu Linux endpoints and centralized Wazuh Manager.

### Verification Procedure 
Agent connectivity can be verified through the Wazuh Dashboard.
Verification steps:
1. Access the Wazuh Dashboard.
2. Navigate to the endpoint or agent management section.
3. Locate the registered Windows 10 endpoint.
4. Located the registered Ubuntu Linux endpoint.
5. Verify that both endpoints display an Active connection status.

#### Screenshot Evidence
![Wazuh Endpoint Connectivity](Screenshots/wazuh-connected-agents.png)
Wazuh Dashboard Displaying registered and connected endpoints.

#### Security Relevance
Agent connectivity verification is essential for maintaining visibility across monitored endpoints.
Disconnected agents may prevent the ability to receive the current endpoint security telemetry.
Verifying agent connectivity helps ensure that monitored systems remain visible within the centralized SOC environment.

---
### Phase 3: Windows Sysmon Integration 
#### Overview
The third phase of this project focused on implementing advanced Windows endpoint monitoring using Microsoft Sysmon (Sysmon Monitor) and integrating its security telemetry with the Wazuh Security Information and Event Management (SIEM) infrastructure.
Sysmon is a Windows system service that provides detailed visibility into system activities, including process execution, file creation, registry modifications, and other security-relevant events.
The primary objectives of this phase were:

- Install and configure Microsoft Sysmon on the Windows 10 virtual machine.
- Enable detailed Windows endpoint security monitoring
- Configure the Wazuh agent to collect Sysmon security events.
- Verify Sysmon event generation using Windows PowerShell.
- Identify and analyze security-relevant Sysmon event IDs.
- Prepare endpoint telemetry for centralized monitoring within wazuh
---

#### 3.1 Sysmon Installation and Configuration
Microsoft Sysmon was installed on the Windows 10 virtual machine to enhance endpoint security monitoring capabilities.
Sysmon provides detailed system activity information that can assist in detecting suspicious behaviour and investigating potential security incidents.
The installation was performed on the Windows 10 endpoint already integrated with the Wazuh SIEM infrastructure.

**Sysmon Monitoring Capabilities:**
- Process creation and execution monitoring.
- File creation monitoring.
- Windows registry modification tracking.
- Process execution metadata collection.
- Network connection monitoring when enable.
- Detailed Windows endpoint activity logging.

#### Sysmon Service Verification:
**Executed Command:**
```bash
Get-Service *Sysmon*
```
**Screenshot Evidence:**
![Sysmon Service Verification](Screenshots/sysmon-service-verification.png)

#### Security Relevance: 
Sysmon enhances endpoint visibility by collecting detailed system activity information.
This telemetry can assist in identifying suspicious processes, unauthorized applications, malicious Scripts, and potentially malicious system modifications.

---
#### 3.2 Sysmon Event Log Verification
After configuring Sysmon, I verified that the Windows endpoint was successful generating security events.
The verification was performed using Windows Powershell with administartive priviledges.

**Command Executed:**
```bash
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10
```

**Verification Results:**
The PowerShell output confirmed that Sysmon was actively generating Windows security events.
The following event IDs were obsereved:
- Event ID 1: Process Creation.
- Event ID 11: File Creation.
- Event ID 13: Registry Value Set.
The generated security events contained information including:
- Event timestamps.
- Event identifiers.
- Event providers.
- Event description
- Event severity levels.

**Screenshot Evidence:**
![Sysmon Event Log Verification](Screenshots/sysmon-event-log-verification.png)

**Security Relevance:**
Sysmon Event ID 1 provides visibility into process execution and can help identify suspicious command-line activities.
Sysmon Event ID 11 records file creation activities that may be relevant during malware investigations.
Sysmon Event ID 13 records registry value modification that may indicate suspicious system changes or potential persistence mechanisms.
These events provide valuable telemetry for security monitoring and incident investigation.

---

#### 3.3 Wazuh Agent Configuration for Sysmon Integration
The Wazuh agent installed on the Windows 10 endpoint was configured to collect security events generated by Microsoft Sysmon.
The Wazuh agent configuration file is located at:
```text
C:\Program Files (x86)\ossecc-agent\ossec.conf
```

**Executed Command:**
```bash
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```
**Sysmon Event Collection Configuration:**
The following XML configuration was included within the existing Wazuh agent configuration:
```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

**Configuration Explanation:**
- Location: Specifies the Windows Event Log channel containing Sysmon security events.
- Log Format: Configures the Wazuh agent to collect events using the Windows Event Channel format.
This configuration allows the Wazuh agent to collect Sysmon security telemetry and forward it to the Wazuh Manager for processing.

**Screenshot Evidence:**
![Wazuh Agent Sysmon Configuration](Screenshots/wazuh-agent-sysmon-configuration.png)

**Security Relevance:**
Integrating Sysmon with Wazuh enables centralized collection of detailed Windows endpoint security telemetry.
This improves endpoint visibility and supports threat detection, event correlation and security incident investigation.

---

#### 3.4 Centralized Security Event Collection Architecture
The Sysmon integration establishes a security event collection workflow between the Windows 10 endpoint and the centralized Wazuh SIEM infrastructure.

**Architecture Overview:**
```text
       +----------------------------------------------------------+
       |                  WINDOWS 10 ENDPOINT                     |
       |                                                          |
       |                   Microsoft Sysmon                       |
       |                           |                              |
       |                           v                              |
       |                  Windows Event Log                       |
       |                           |                              |
       |                           v                              |
       |                      Wazuh Agent                         |
       |----------------------------------------------------------+
                                   |
                                   |
                           Agent Communication
                                   |
                                   v
        +----------------------------------------------------------+
        |                    WAZUH SERVER                          |
        |                                                          |
        |                     Wazuh Manager                        |
        |                           |                              |
        |                           v                              |
        |                      Wazuh Indexer                       |
        |                           |                              |
        |                           v                              |
        |                      Wazuh Dashboard                     |
        +----------------------------------------------------------+
```

**Architecture Explanation:**

1. Microsoft Sysmon monitors security-relevant activities on the Windows 10 endpoint.
2. Sysmon records generated events in the Windows Event Log.
3. The Wazuh agent collects configured Sysmon events.
4. The Wazuh agent forwards collected events to the Wazuh Manager.
5. The Wazuh Manager processes security events and evaluates detection rules.
6. Generated alerts are forwarded for indexing and visualization through the Wazuh infrastructure.

**Security Relevance:**
Centralized security monitoring allows the investigation of endpoint activities through a unified monitoring platform.
This reduces the need to examine endpoint logs individually and supports security event correlation across monitored systems.

---





### Phase 4: Security Event Monitoring 
#### Overview 
This phase focuses on monitoring, filtering and analyzing security events generated by windows 10 endpoint and collected by the Wazuh SIEM platform.
The objective is to demonstrate how a SOC analyst uses centralized security logs to identify authentication activity, investigate failed logon attempts and monitor endpoint events.
Security events were generated on the Windows endpoint and investigated through the Wazuh Dashboard using the Threat Hunting interface.

---

#### 4.1 Accessing the Wazuh Security Monitoring Dashboard
The Wazuh Dashboard was accessed to monitor security events collected from the integrated Windows 10 endpoint.
The Threat Hunting section was used to search, filter and investigate endpoint security logs.

**Activities Performed:**
1. Logged into the Wazuh Dashboard.
2. Navigated to the Threat Hunting section.
3. Selected the appropriate time range for security event investigation.
4. Located the Windows 10 endpoint within the collected security data.
5. Reviewed the available security events generated b the endpoint.

**Verification Results:** 
The Windows 10 was visible within the Wazuh monitoring interface and security event data was available for investigation.

**Screenshot Evidence:**
![Wazuh Security Monitoring Dashboard](Screenshots/wazuh-security-monitoring-dashboard.png)

**Security Relevance:**
Centralized monitoring allows a SOC analyst to investigate endpoint activities from a single platform instead of manually reviewing logs on individual systems.

---

#### 4.2 Monitoring Windows Failed Logon Events
Failed logon events were generated on the Windows 10 endpoint to simulate unsuccessful authentication activity.
These events were investigated through the Wazuh Dashboard to identify authentication failures.

**Windows Security Event:**
- Event ID: `4625`
- Event Description: An account failed to log on.

**Search Query Executed:**
```text
data.win.system.eventID:4625
```

**Activities Performed:**
1. Generated a failed logon attempt on the Windows 10 endpoint.
2. Opened the Wazuh Dashboard and navigated to the Threat Hunting.
3. Applied the Event ID 4625 search query.
4. Located the failed authentication event.
5. Examined the event details to identify the affected account and event timestamp.
6. Reviewed the available authentication information for investigation.

**Verification Results:**
The failed logon event was successfully collected and displayed in the Wazuh Dashboard.
The event confirmation that Windows authentication failures were being monitored by the SIEM platform.

**Screenshot Evidence:**
![Windows Incorrect Password Screenshot](Screenshots/windows10-incorrect-password-screenshot.png)

![Windows Failed Logon Events](Screenshots/windows-failed-logon-event.png)

**Security Relevance:**
Failed logon events can provide indicators of suspicious authentication activity, including repeated password failures, attempted unauthorized access and possible brute-force behavior. 
Monitoring these events helps to identify authentication patterns that may require further investigation.

---

#### 4.3 Monitoring Windows Successful Logon Events
Successful logon events were monitored to observe normal authentication activity on the Windows 10 endpoint.

**Windows Security Event:**
- Event ID: `4624`
- Event Description: An account was successfully logged on.

**Search Query Executed:**
```text
data.win.system.eventID:4624
```

**Activities Performed:**
1. Accessed the Wazuh Threat Hunting interface.
2. Applied the Event ID 4624 search query.
3. Filtered the collected Windows authentication events.
4. Examined the available event details.
5. Reviewed the username, logon type, computer name and source IP address

**Verification Results:**
Successful Windows logon events were identified through the Wazuh Dashboard.
The collected events provided visibility into authentication activity on the Windows 10 endpoint.

**Screenshot Evidence:**
![Windows Successful Logon Events](Screenshots/windows-successful-logon-events.png)

**Security Relevance:**
Successful Logon monitoring helps establish normal account activity and provides useful context when investigating suspicious authentication events.
When correlated with failed logon activity, successful logon events can help identify potentially unauthorized access.

---

#### 4.4 Monitoring Windows Account Activity
Windows account-related security events can provide visibility into changes affecting user account on the endpoint.
The following event identifiers are relevant to account activity monitoring:
| Event ID | Security Event |
|---|---|
| 4720 | A user account was created |
| 4722 | A user account was enabled |
| 4723 | An attempt was made to change an account password |
| 4724 | An attempt was made to reset an account password |
| 4725 | A user account was disabled |
| 4726 | A user account was deleted |

**Search Query Example:**
```text
data.win.system.eventID:4722
```
This query can be used to investigate Windows account enablement events when the relevant event has been collected.

**Activities Performed:**
1. Reviewed Windows account-related security events available in Wazuh.
2. Identified relevant Event IDs associated with account management.
3. Used event filtering to investigate specific account activities.
4. Examined the available event details to understand the account operation.

**Verification Results:**
Account-related events can be filtered and investigated through the Wazuh Dashboard when generated and successfully collected by the endpoint.

**Security Relevance:**
Monitoring account management activities helps identify potentially unauthorized account creation, account enablement, password changes and modification that may affect the security of the environment.

---

#### 4.5 Security Event Analysis and Investigation
The collected Windows security events were reviewed to understand how endpoint activities can be investigated through a centralized SIEM platform.

**Investigation Process:**
1. Identified the security event using its Event ID.
2. Filtered the event through the Wazuh Threat Hunting interface.
3. Reviewed the event timestamp and affected endpoint.
4. Examined the available user and authentication information.
5. Considered the security relevance of the event.
6. Determined whether the event required further investigation.

**Verification Results:**
The Wazuh Dashboard provided access to collected Windows security events and allowed filtering based on specific Event IDs.
This demonstrated the use of centralized security logs for endpoint monitoring and preliminary investigation.

**Security Relevance:**
Security event analysis is a fundamental SOC activity.
It enables analysts to distinguish routine endpoint activity from events that indicated suspicious behavior and require escalation or further investigation.

---

#### 4.6 Verification Summary
The following monitoring activities were demonstrated during this phase:
| Activity | Event ID | Verification |
|---|---|---|
| Failed Windows Logon | 4625 | Event identified and reviewed |
| Successful Windows Logon | 4624 | Event filtered and reviewed |
| Account Activity Monitoring | 4720-4726 | Relevant account events identified for investigation | 
| Security Event Analysis | Multiple | Events reviewed through Threat Hunting |

**Verification Outcome:**
The Wazuh SIEM platform provided centralized visibility into Windows security events generated by the endpoints.
By collecting and analyzing Windows authentication and account-related events, the Wazuh SIEM platform supports:

- Detection of suspicious authentication attempts
- Monitoring of user activity
- Identification of potentially unauthorized access
- Centralized endpoint security visibility
- Preliminary security event investigation
- Improved incident detection and response capabilities.

This phase demonstrates practical SOC monitoring skills using Wazuh and Windows security logs.

---

### Phase 5: Custom Detection Rules 
#### Overview 
This phase focuses on creating and implementing custom detection ruled within the Wazuh SIEM platform to identify specific security events generated by the Windows 10 endpoint.
The objective is to move beyond monitoring existing security events and develop custom detection logic that enables Wazuh to identify potentially suspicious activities and generate security alerts.
A custom detection rule was created to monitor the enabling of the Windows Guest account using Windows Security Event ID `4722`.

---

#### 5.1 Creating a Custom Wazuh Detection Rule 
Custom detection rules were configured on the Wazuh Server to identify specific Windows security events.

**Configuration File:**
```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```
The `local_rules.xml` file was used to define the custom detection logic.

**Custom Detection Rule:**
```xml
<group name="windows,windows_security,account_changed, adduser">
  <rule id="100200" level="12">
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4722$</field>
    <field name="win.eventdata.targetUserName">^Guest$</field>
    <description>CYBERT-Toby Windows Guest account was enabled;</description>
    <mitre>
       <id>T1098</id>
    </mitre>
   </rule>
</group>
```

**Rule Configuration Details:**
- Rule ID: `100200`
- Alert Level: `12`
- Event ID: `4722`
- Target Account: `Guest`
- Detection Type: Windows Account Monitoring

**Detection Logic:**
The rule identifies Windows account enablement events where the target account is named `Guest`.
The detection is triggered when the collected event matches both the specified Event ID and the target username.

---

#### 5.2 Validating the Custom Rule Configuration
After creating the custom detection rule, the Wazuh configuration was validated to identify possible syntax or configuration errors.

**Command Executed:**
```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```
The validation process checks the Wazuh analysis configuration, including the custom rules.

**Activities Performed:**
1. Saved the custom detection rule in `local_rules.xml`.
2. Executed the Wazuh analysis configuration validation command.
3. Reviewed the validation output for errors.
4. Confirmed the configuration was ready for testing.

**Screenshot Evidence:**
![Local Xml Rule](Screenshots/local-xml-rules.png)

**Verification:**
The configured validation command was used to check the custom rule before restarting the Wazuh Manager.

---

#### 5.3 Restarting and Verifying the Wazuh Manager
The Wazuh Manager was restarted to load the newly created custom detection rule.
**Command Executed:**
```bash
sudo systemctl restart wazuh-manager
```
The service status was checked to verify that the Wazuh Manager was running.

**Verification Command:**
```bash
sudo systemctl status wazuh-manager
```
**Expected Service Status:**
```text
Active: active (running)
```
**Verification Results:**
The Wazuh Manager service status was used to confirm that the SIEM platform was operational after the custom rule configuration.

---

#### 5.4 Generating a Windows Account Security Event
A Windows account management event was generated on the Windows 10 endpoint to test the custom detection rule.
**Windows Security Event:**
- Event ID: `4722`
- Event Description: A user account was enabled.
- Target Account: `Guest`

**PowerShell Command:**
```powershell
Enable-LocalUser -Name "Guest"
```
This command enables the local Guest account and generates the corresponding Windows account management event when auditing is configured.
After generating the event, the Guest account was disabled again to restore the endpoint's previous security state.

**Restoration Command:**
```powershell
Disable-LocalUser -Name "Guest"
```

**Screenshot Evidence:**
![Windows Account Security Event](Screenshots/windows-account-security-event.png)

**Security Relevance:**
Enabling a built-in account unexpectedly may introduce an unauthorized access opportunity.
Monitoring account enablement events helps identify potentially suspicious account modification and supports endpoint security investigations.

---

#### 5.5 Verifying the Custom Detection Alert in Wazuh
After generating the Windows account enable event, the Wazuh Dashboard was used to investigate the collected security event.

**Search Query:**
```text
data.win.eventdata.targetUserName:Guest AND data.win.system.eventID:4722
```

**Activities Performed:**
1. Accessed the Wazuh Dashboard.
2. Navigated to the Threat Hunting section.
3. Applied the search query for Event ID `4722` and the Guest account.
4. Located the collected Windows account management event.
5. Examined the event details and associated alert.
6. Verified the custom rule ID and alert description where the rule matched.

**Custom Rule Details:**
- Rule ID: `100200`
- Rule Description: Security Alert: Windows Guest account has been enabled.
- Event ID: `4722`

**Verification Results:**
The generated Windows account management event was investigated through the Wazuh Dashboard to verify the custom detection logic.

---

#### 5.6 Verification Summary
The following activities were performed as part of the custom detection rule implementation:
| Activity | Verification |
|---|---|
| Custom Wazuh rule creation | Rule defined in `local_rules.xml` |
| Configuration validation | Wazuh analysis validation command executed |
| Wazuh Manager restart | Service status checked |
| Windows account event generation | Event ID `4722` generated |
| Custom alert investigation | Event searched in Wazuh Dashboard |
| Endpoint security restoration | Guest account disabled after testing |

---

#### Security Relevance 
Custom detection rule allow SOC analysts to define detection logic based on specific security requirements and observed threats.
This phase demonstrates how Wazuh can be extended beyond default monitoring capabilities to identify targeted security activities.
Custom detection rules support:
- Identification of suspicious account modification
- Monitoring of privileged or sensitive account activity
- Detection of potentially unauthorized access opportunities
- Improved security event visibility
- Development of threat-specific detection logic
- Practical alert validation and investigation

---

## Project Conclusion

### Project Summary
This project involved the deployment, configuration and implementation of a hands-on Security Operation Center (SOC) monitoring environment using Wazuh SIEM.
This lab was designed to demonstrate essential SOC operations, including SIEM deployment, endpoint integration, security event collection, centralized monitoring, event investigation and custom detection rule development.
Windows 10 and Ubuntu endpoints were integrated into the Wazuh SIEM environment to provide centralized visibility into the endpoint security activities.

---

### Key Skills and Technical Experience Gained 
Through the implementation of this project, i gained practical experience in the following areas:
1. **SIEM Deployment and Configuration:** Deployed and configured Wazuh SIEM for centralized security monitoring.
2. **Endpoint Integration:** Integrated Windows 10 and Ubuntu endpoints into the Wazuh monitoring environment.
3. **Endpoint Monitoring:** Installed and configured Sysmon to improve visibility into Windows system activities.
4. **Security Event Monitoring:** Monitored and investigated Windows security events using Event IDs and Wazuh search queries.
5. **Authentication Monitoring:** Identified and examined successful failed Windows authentication activities.
6. **Custom Detection Engineering:** Created custom Wazuh detection rules to identify specific Windows account management activities.
7. **Configuration Validation:** Validated custom detection configurations and verified Wazuh Manager service operation.
8. **Security Investigation:** Developed an understanding of security event analysis, detection logic and endpoint monitoring.

---

### Tools and Technologies Used
- **Wazuh SIEM:** Centralized security monitoring, log analysis and threat detection.
- **Ubuntu Server:** Wazuh server deployment and management.
- **Windows 10:** Endpoint monitoring and security event generation.
- **Ubuntu Endpoint:** Linux endpoint integration and monitoring.
- **Sysmon:** Windows system activity monitoring.
- **VMware:** Virtualized lab environment.
- **Windows PowerShell:** Endpoint administration and security event generation.
- **GitHub:** Project documentation and evidence management.

---

### Project Outcome
The project established a hands-on SOC monitoring environment with centralized endpoint visibility through Wazuh SIEM.
The implementation demonstrated how security events generated by monitored endpoints can be collected, analyzed and investigated through a centralized security monitoring platform.
It also provided practical experience in developing custom detection logic to identify specific security activities beyond basic event monitoring.

---

### Final Remarks
This project represents an important milestone in developing my practical cybersecurity and SOC analysis skills.
Building this environment provided hands-on exposure to SIEM deployment, endpoint integration, security event monitoring and custom detection rule development.
It strengthened my understanding of how SOC analysts use centralized monitoring platforms to identify, analyzed and investigate potentially suspicious activities across an organization's IT infrastructure.
The experience gained through this project provides a foundation for further development in Security Operation, Threat Detection and Incident Response.

---

**Project Status:** Core lab implementation completed.

