## Product Families
- Microsoft Defender - Office 365, Endpoint(EDR), XDR, Cloud, Identity, Vulnerability Management, Threat Intelligence (MTI), Cloud Apps, Security Exposure Management, IoT, Business
- Microsoft Sentinel - SIEM
- Microsoft Entra - Active Directory
- Microsoft Intune - Endpoint management and Device compliance
- Microsoft Purview - Data Loss Prevention


## Microsoft Sentinel
**What's SIEM?**
Security Information and Event Management is a tool used to 
- collect and analyze logs, (Log ingest)
- perform correlations, (Visualize)
- create alerts and incidents based on rules.

**What's Microsoft Sentinel?**
It's a cloud-native SIEM service running in Azure. That gives a leverage of up and running SIEM within minutes. 
- can **collect** data across any virtual source. (on-prem and cloud integrations)
- **detect and investigate** quickly using in-built ML and MTI.
- allows automate threat **response** using playbooks.

### [Sentinel Setup Flow](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Training/Azure-Sentinel-Training-Lab/Modules/Module-1-Setting-up-the-environment.md#exercise-1-the-azure-sentinel-workspace )
* Azure tenant
  * subscription
    * resource group
      * workspace
        * sentinel

### Advanced Security Information Model (ASIM) is a layer that helps normalise logs from multiple sources.
<img src="https://learn.microsoft.com/en-us/azure/sentinel/media/normalization/asim-architecture.png" width=600> 

### Managing Data 
- Log ingested using **Data Connectors**
- Log stored using **Log Analytics** (query using KQL)
- Log visualized using **Workbooks** ([setting up dashboards](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/azure-sentinel-workbooks-101-with-sample-workbook/ba-p/1409216#:~:text=In%20Azure%20Sentinel%2C%20Workbooks%20contain%20a%20large%20pool,based%20on%20the%20user%E2%80%99s%20vision%20and%20use%20case))
- **Analytics** are rules in sentinel workspace, can enable analytics alerts (custom ones and ML generated)
- **Workspace** is a central space to view and manage all resources you create, kinda Homepage.
- **Notebooks** allows extensive advanced lookups and querying in interactive environment using Jupyter Notebooks (2 libraries for API access: Kqlmagic and msticpy)
- **Watchlists** lets you suppress items against rules (whitelist of users or High value IP's)
- **Playbooks** are linked Logic Apps, triggered via automation rules when conditions are met on incidents. 

Azure roles grant access across all your Azure resources. They include Log Analytics workspaces and Microsoft Sentinel resources: **Owner, Contributor and Reader**

Log Analytics roles grant access across all your Log Analytics workspaces: **Log Analytics Contributor and Log Analytics Reader**

### Microsoft Sentinel roles and allowed actions

| Roles                                                    | Create and run playbooks | Create and edit workbooks, analytic rules, and other Microsoft Sentinel resources | Manage incidents such as dismissing and assigning | View data incidents, workbooks, and other Microsoft Sentinel resources |
|----------------------------------------------------------|--------------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------------------------------------------------------------------------|
| Microsoft Sentinel Reader                                | No                       | No                                                                                                | No                                                | Yes                                                                                         |
| Microsoft Sentinel Responder                             | No                       | No                                                                                                | Yes                                               | Yes                                                                                         |
| Microsoft Sentinel Contributor                           | No                       | Yes                                                                                               | Yes                                               | Yes                                                                                         |
| Microsoft Sentinel Contributor and Logic App Contributor | Yes                      | Yes                                                                                               | Yes                                               | Yes                                                                                         |


**Three Sentinel Log types:**

<img src="https://github.com/gsause/prepare-for-sc200/assets/56256359/1d12e3c1-14f0-4e22-8731-425b6d8ef103" width=600>
 
- Analytics Logs are ideal for investigation and correlations. Alerts supported and standard ingestion costs.
- Basic Logs supports specific data types have lowers costs, alerts are not supported and retention (max 8 days).
- Archive Logs compliance storage up to 7 years, Search Jobs or Restore to get that to Analytics Logs.

### Microsoft Sentinel Tables
| Table                       | Description                                                                                   |
|-----------------------------|-----------------------------------------------------------------------------------------------|
| SecurityAlert               | Contains Alerts Generated from Sentinel Analytical Rules. Also, it could include Alerts created directly from a Sentinel Data Connector. |
| SecurityIncident            | Alerts can generate Incidents. Incidents are related to Alert(s).                             |
| ThreatIntelligenceIndicator | Contains user-created or data connector ingested Indicators such as File Hashes, IP Addresses, Domains. |
| Watchlist                   | A Microsoft Sentinel watchlist contains imported data.                                        |
| AzureActivity             | Entries from the Azure Activity log that provides insight into any subscription-level or management group level events that have occurred in Azure. |
| AzureDiagnostics          | Stores resource logs for Azure services that use Azure Diagnostics mode. Resource logs describe the internal operation of Azure resources. |
| AuditLogs                 | Audit log for Microsoft Entra ID. Includes system activity information about user and group management, managed applications, and directory activities. |
| CommonSecurityLog         | Syslog messages using the Common Event Format (CEF).|                                                                           
| McasShadowItReporting     | Microsoft Defender for Cloud Apps logs|                                                                                           
| OfficeActivity            | Audit logs for Office 365 tenants collected by Microsoft Sentinel. Including Exchange, SharePoint and Teams logs.|                
| SecurityEvent             | Security events collected from windows machines by Azure Security Center or Microsoft Sentinel|                                   
| SigninLogs                | Azure Activity Directory Sign-in logs |                                                                                           
| Syslog                    | Syslog events on Linux computers using the Log Analytics agent. |                                                                 
| Event                     | Sysmon Events collected from a Windows host. |                                                                                     
| WindowsFirewall           | Windows Firewall Events|                                                                                                          
| AlertEvidence | Files, IP addresses, URLs, users, or devices associated with alerts|
| CloudAppEvents | Events involving accounts and objects in Office 365 and other cloud apps and services|
| DeviceEvents | Multiple event types, including events triggered by security controls such as Windows Defender Antivirus and exploit protection|
| DeviceFileCertificateInfo | Certificate information of signed files obtained from certificate verification events on endpoints |
| DeviceFileEvents | File creation, modification, and other file system events|
| DeviceImageLoadEvents | DLL loading events |
| DeviceInfo | Machine information, including OS information |
| DeviceLogonEvents | Sign-ins and other authentication events on devices |
| DeviceNetworkEvents | Network connection and related events |
| DeviceNetworkInfo | Network properties of devices, including physical adapters, IP and MAC addresses, as well as connected networks and domains |
| DeviceProcessEvents | Process creation and related events |
| DeviceRegistryEvents | Creation and modification of registry entries |
| EmailEvents | Microsoft 365 email events, including email delivery and blocking events |
| EmailPostDeliveryEvents | Security events that occur post-delivery, after Microsoft 365 has delivered the emails to the recipient mailbox |
| EmailUrlInfo | Information about URLs on emails |
| EmailAttachmentInfo | Information about files attached to Office 365 emails|
| IdentityDirectoryEvents | Events involving an on-premises domain controller running Active Directory (AD). |
| IdentityLogonEvents | Authentication events on Active Directory and Microsoft online services |
| IdentityQueryEvents | Queries for Active Directory objects, such as users, groups, devices, and domains|





