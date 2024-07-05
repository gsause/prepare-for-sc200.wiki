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
![Source: Normalization and the Advanced Security Information Model (ASIM) | Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/media/normalization/asim-architecture.png)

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
![image](https://github.com/gsause/prepare-for-sc200/assets/56256359/1d12e3c1-14f0-4e22-8731-425b6d8ef103)
- Analytics Logs are ideal for investigation and correlations. Alerts supported and standard ingestion costs.
- Basic Logs supports specific data types have lowers costs, alerts are not supported and retention (max 8 days).
- Archive Logs compliance storage up to 7 years, Search Jobs or Restore to get that to Analytics Logs.

## KQL




