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

### setting up sentinel
* Azure tenant
  * subscription
    * resource group
      * workspace
        * sentinel

### Data is 
- ingested using **Data Connectors**
- stored using **Log Analytics** (query using KQL)
- visualized using **Workbooks** (dashboards)

![Source: Normalization and the Advanced Security Information Model (ASIM) | Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/media/normalization/asim-architecture.png)

- Can enable Analytics alerts within MSentinel workspace (custom ones and ML generated). 
- An incident is created for triggered alerts, that gives you map and its timeline.