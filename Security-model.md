# Overview
This page contains the application threat model and detected threats report for JustEatIt project.  
The model was created with [Microsoft Threat Modeling Tool](https://aka.ms/threatmodelingtool).  
Threat model can be found [here](https://github.com/TroianArt/FundsManager/blob/master/models/FundsManager.tm7) and HTML version of the report can be found [here](https://github.com/TroianArt/FundsManager/blob/master/models/report.htm).

## Threat Modeling Report

**Threat Model Name:** FundsManager Threat Model  
**Owner:** FishStickPon Team 
**Reviewer:** 
**Contributors:**
**Description:** Desktop application for money tracking. 

### Threat Model Summary

<table>
  <tr> <td>Not Started</td> <td>0</td> </tr>
  <tr> <td>Not Applicable</td> <td>3</td> </tr>
  <tr> <td>Needs Investigation</td> <td>4</td> </tr>
  <tr> <td>Mitigation Implemented</td> <td>14</td> </tr>
  <tr> <td>Total</td> <td>21</td> </tr>
  <tr> <td>Total Migrated</td> <td>0</td> </tr>
</table>

## Diagram: Diagram 1

![Threat Diagram](https://github.com/TroianArt/FundsManager/blob/master/Content/security%20diagram.png)

## Interaction: API Request

![API Diagram](https://github.com/TroianArt/FundsManager/blob/master/Content/api_security.png)

**1. An adversary may spoof FundManager Application and gain access to Web API**

<table>
  <tr> <td>State</td> <td>Mitigation Implemented</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Spoofing</td> </tr>
  <tr> <td>Description</td> <td>If proper authentication is not in place, an adversary can spoof a source process or external entity and gain unauthorized access to the Web Application</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>API is public, so authentication is not needed</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**2. Spoofing the NBU API Process**

<table>
  <tr> <td>State</td> <td>Not Applicable</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Spoofing</td> </tr>
  <tr> <td>Description</td> <td>NBU API may be spoofed by an attacker and this may lead to information disclosure by FundManager Application. Consider using a standard authentication mechanism to identify the destination process.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td></td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

## Interaction: DB query

![DB Diagram](https://github.com/TroianArt/FundsManager/blob/master/Content/db_security.png)

## Interaction: DB query response

![DB Diagram](https://github.com/TroianArt/FundsManager/blob/master/Content/db_security.png)

**15. Spoofing of Destination Data Store Azure SQL Database**

<table>
  <tr> <td>State</td> <td>Mitigation Implemented</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Spoofing</td> </tr>
  <tr> <td>Description</td> <td>Azure SQL Database may be spoofed by an attacker and this may lead to data being written to the attacker's target instead of Azure SQL Database. Consider using a standard authentication mechanism to identify the destination data store.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Hardcoded connection string :handshake:</td> </tr>
  <tr> <td>SDL Phase</td> <td>Design</td> </tr>
</table>

**16. An adversary may spoof an Azure administrator and gain access to Azure subscription portal**

<table>
  <tr> <td>State</td> <td>Mitigation Implemented</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Spoofing</td> </tr>
  <tr> <td>Description</td> <td>IAn adversary may spoof an Azure administrator and gain access to Azure subscription portal if the administrator's credentials are compromised.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable Azure Multi-Factor Authentication for Azure Administrators.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**17. An adversary having access to the storage container (e.g. physical access to the storage media) may be able to read sensitive data**

<table>
  <tr> <td>State</td> <td>Not Applicable</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Information Disclosure</td> </tr>
  <tr> <td>Description</td> <td>An adversary having access to the storage container (e.g. physical access to the storage media) may be able to read sensitive data.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable Transparent Data Encryption (TDE) on Azure SQL Database instances to have data encrypted at rest. Use the Always Encrypted feature to allow client applications to encrypt sensitive data before it is sent to the Azure SQL Database.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**18. An adversary can gain long term, persistent access to an Azure SQL DB instance through the compromise of local user account password(s)**

<table>
  <tr> <td>State</td> <td>Mitigation Implemented</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation Of Privilege</td> </tr>
  <tr> <td>Description</td> <td>An adversary can gain long term, persistent access to an Azure SQL DB instance through the compromise of local user account password(s).</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>It is recommended to rotate user account passwords (e.g. those used in connection strings) regularly, in accordance with your organization's policies. Store secrets in a secret storage solution (e.g. Azure Key Vault).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**19. An adversary may abuse weak Azure SQL Database configuration**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation Of Privilege</td> </tr>
  <tr> <td>Description</td> <td>An adversary may abuse weak Azure SQL Database configuration.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td> Mitigation(s):	Enable SQL Vulnerability Assessment to gain visibility into the security posture of your Azure SQL Database instances. Acting on the assessment results help reduce attack surface and enhance your database security.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Design</td> </tr>
</table>

## Interaction: HTTPS Response

![API Diagram](https://github.com/TroianArt/FundsManager/blob/master/Content/api_security.png)

**20. An adversary may spoof FundManager Application and gain access to Web API**

<table>
  <tr> <td>State</td> <td>Mitigation Implemented</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Tampering</td> </tr>
  <tr> <td>Description</td> <td>If a dataflow contains XML, XML processing threats (DTD and XSLT code execution) may be exploited.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>.NET XmlReader provides mitigations for this case.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**21. Potential Process Crash or Stop for NBU API**

<table>
  <tr> <td>State</td> <td>Mitigation Implemented</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial Of Service</td> </tr>
  <tr> <td>Description</td> <td>NBU API crashes, halts, stops or runs slowly; in all cases violating an availability metric.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Add one more currency API for reserve</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>