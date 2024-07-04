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

### Setting up Sentinel
[Sentinel setup flow](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Training/Azure-Sentinel-Training-Lab/Modules/Module-1-Setting-up-the-environment.md#exercise-1-the-azure-sentinel-workspace )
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
- Log visualized using **Workbooks** (dashboards)
- **Analytics** are rules in sentinel workspace, can enable analytics alerts (custom ones and ML generated)
- ** Workspace** is a central space to view and manage all resources you create, kinda Homepage.
- **Notebooks** allows extensive advanced lookups and querying in interactive environment using Jupyter Notebooks (2 libraries for API access: Kqlmagic and msticpy)
- **Watchlists** lets you suppress items against rules (whitelist of users or IP's)
- **Playbooks** are linked Logic Apps, triggered via automation rules when conditions are met on incidents. 

## KQL




