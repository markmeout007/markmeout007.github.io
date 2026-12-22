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
