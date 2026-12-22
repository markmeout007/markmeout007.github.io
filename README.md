# Mark Ian Abayon Career Portfolio
This portfolio highlights my hands-on experience on the processes, documentations, and methodologies I have applied in investigating, analyzing, and responding to various security incidents using the Endpoint Detection and Response (EDR) tools deployed across my clients’ environments. 

Additionally, this portfolio demonstrates my experience in Major Incident Management, highlighting the processes, responsibilities, and operational practices involved in coordinating critical incident responses, managing cross-functional technical teams, and facilitating timely service restoration across multiple client environments.


**Microsoft Defender Endpoint**


**--Phishing Security Incident Investigation and Response--**

**Initial Investigation and Alert Analysis**

- Conduct a comprehensive investigation of the security alert by reviewing the process tree, alert timeline, and associated endpoint activities within the Endpoint Detection and Response (EDR) platform.
  
- Identify, analyze, and document suspicious URLs, IP addresses, and other potential Indicators of Compromise (IOCs) associated with the phishing incident.

**Endpoint and User Compromise Assessment**
   
- Assess whether the affected endpoint or the user account has been compromised because of the phishing incident.
  
- Analyze network connection logs and endpoint telemetry to determine whether the affected device successfully established connections to IP addresses associated with identified phishing URLs.

**Threat Intelligence Analysis and IOC Validation**
   
- Utilize threat intelligence platforms, including VirusTotal and BrightCloud, to assess the reputation, threat classification, and potential maliciousness of suspicious URLs and IP addresses.
  
- Document threat intelligence findings with available security telemetry to distinguish potentially malicious indicators from legitimate or benign activities.

**Indicator Blocking and Threat Containment**

- Identify confirmed or high-confidence malicious URLs and IP addresses based on threat intelligence findings, reputation scores, and supporting investigation evidence.
  
- Add validated malicious indicators to the Indicators of Compromise (IOC) block list in Microsoft Defender for Endpoint (MDE) to prevent further communication with identified threats.

- Document the justification for each blocked indicator, including its associated threat classification, reputation findings, and relevance to the security incident.

**Advanced Endpoint Investigation and Remediation**

- Perform additional endpoint investigations to identify potential malicious downloads, payload execution, suspicious child processes, and other indicators of post-compromise activity.
  
- Analyze process execution behavior and associated security telemetry to determine whether the phishing attempt resulted in malware execution or unauthorized system modifications.

- Coordinate appropriate remediation actions, including device isolation from the network and then device reimaging or replacement, when confirmed validated malicious indicators to the Indicators of Compromise (IOC) block list in Microsoft Defender for Endpoint (MDE) to prevent further communication with identified threats.

**User Account Security and Identity Protection**

- Coordinate with the Domain Administration or Identity Management team to implement appropriate account containment and remediation measures when potential credential compromise is identified.

- Security measures may include:

  o Password Reset: Initiate a password reset to prevent unauthorized access using potentially compromised credentials.

  o Multi-Factor Authentication (MFA) Reset: Reset or revoke affected MFA authentication methods or tokens.

  o Active Session Revocation: Revoke active authentication sessions to reduce the risk of continued unauthorized access.

  o Microsoft Entra ID Sign-in Restriction: Temporarily block user sign-in to prevent further unauthorized authentication attempts until the account has been  secured.

- Validate the completion of required identity protection measures before considering the account secure

**Endpoint Security Validation**
   
- Initiate a full antivirus scan on the affected endpoint to identify potential malicious files, malware infections, or other security threats.
  
- Review antivirus scan results and correlate findings with the initial EDR investigation to determine whether additional remediation is necessary.

**End-User Communication and Incident Verification**

- Coordinate with the affected end user to validate the circumstances surrounding the phishing incident.
  
- Confirm whether the user interacted with suspicious email links, accessed potentially malicious websites, downloaded attachments, or entered credentials on suspicious webpages.

- Gather relevant information from the end user to support the investigation and determine whether additional security measures are required.

**Post-Incident Monitoring and Ticket Closure**

- Continue monitoring the affected endpoint and associated user account for recurring alerts, suspicious network connections, or additional indicators of compromise.
  
- Validate the results of the full antivirus scan and confirm the completion of required containment and remediation activities.

- Document investigation findings, identified indicators, actions performed, and the final security assessment in the incident ticket.

- Proceed with incident closure once the investigation is complete, required remediation has been verified, and no further suspicious activities requiring investigation have been identified.





**CrowdStrike Falcon**

**--Ransomware Security Incident Investigation and Response--**

**Incident Identification and Documentation**
- Gather and analyze security incident details from the CrowdStrike Falcon console.
  
- Document relevant information in the incident management ticket, including:

  o Incident description and detection summary

  o Suspected attack objectives

  o MITRE ATT&CK tactics and techniques

  o Suspicious command-line executions

  o Associated file paths and process information

  o File hashes (MD5, SHA-1, or SHA-256)

  o Affected endpoints and associated users

- Ensure that all relevant findings are accurately recorded to establish a comprehensive incident investigation record.

**Security Incident Investigation and Process Analysis**

- Conduct a detailed investigation of the detected ransomware activity using CrowdStrike Falcon's Process Tree and Event Timeline.
  
- Analyze suspicious process executions, parent-child process relationships, command-line arguments, and associated file activities.

- Identify potentially malicious executables, scripts, and processes involved in the ransomware-related activity.

**Threat Prevention and Ransomware Impact Assessment**

- Verify whether CrowdStrike Falcon successfully detected, blocked, quarantined, or remediated the suspicious files and processes associated with the ransomware activity.
  
- Review available prevention events and detection details to determine whether malicious execution was successfully interrupted.

- Investigate potential indicators of successful ransomware execution, including:

  o Unauthorized file encryption

  o Unexpected file modifications or extensions

  o Suspicious file deletion or renaming activities

- Determine whether the ransomware activity resulted in actual data encryption, unauthorized modifications, or other security impacts on the affected endpoint.

**Threat Intelligence and File Reputation Analysis**

- Perform threat intelligence analysis using reputable online security platforms, such as VirusTotal, to evaluate suspicious file hashes.

- Review file reputation, malware classifications, detection results, and available behavioral indicators.

- Determine whether the suspicious files represent confirmed malicious threats, potentially unwanted applications, or false positive detections

**Indicator of Compromise (IOC) Blocking**

- For confirmed malicious file hashes, implement the appropriate blocking action through CrowdStrike Falcon's IOC Management feature, following established security procedures.

- Verify that the blocking indicators are supported by sufficient technical evidence and threat intelligence findings.

- Document the justification for each blocked indicator, including its relationship to the incident, associated malicious behavior, and supporting investigation findings.

**End-User Validation and IT Support Coordination**

- Coordinate with the IT Support team to contact the affected end user and validate the suspicious activity. Request confirmation regarding the user's awareness of the detected file or application.
  
- Determine whether the suspicious file was intentionally downloaded, accessed, or executed.

- If the activity was user-initiated, establish the file's intended business purpose and whether its use was authorized.

**Endpoint Containment and Remediation**

- If ransomware execution or unauthorized encryption is confirmed, initiate the appropriate incident containment procedures.
  
- Affected endpoint is placed into Network Containment through CrowdStrike Falcon to restrict network communication and reduce the risk of further compromise or lateral movement.

- Coordinate with the IT Support team to arrange endpoint reimaging or replacement when necessary.

**Credential Security and Endpoint Scanning**

- Coordinate with the IT Support team to initiate an end-user credential reset when credential compromise is suspected or required by the incident response procedure.
  
- Initiate an On-Demand Scan through CrowdStrike Falcon on the affected endpoint to identify additional malicious files, ransomware components, and other potential threats.

- Review the scan results to determine whether further investigation or remediation is necessary.

**Post-Remediation Monitoring and Incident Closure**

- Continuously monitor the affected endpoint for recurring ransomware indicators, suspicious process executions, or additional malicious activity.
  
- Review CrowdStrike Falcon detection events, prevention status, and On-Demand Scan results to assess remediation effectiveness.

- Verify that required containment, remediation, and recovery actions have been completed.

- Document the investigation results, technical evidence, threat intelligence findings, implemented security controls, and coordination with the IT Support team.
