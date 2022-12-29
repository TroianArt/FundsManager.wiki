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

## Interaction: DB query

![DB Diagram](https://github.com/TroianArt/FundsManager/blob/master/Content/db_security.png)

## Interaction: DB query response

![DB Diagram](https://github.com/TroianArt/FundsManager/blob/master/Content/db_security.png)

## Interaction: HTTPS Response

![API Diagram](https://github.com/TroianArt/FundsManager/blob/master/Content/api_security.png)