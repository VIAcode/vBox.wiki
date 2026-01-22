## What is "Observability Score"?
It is a KPI under the "Operations" pillar that reflects the current state of monitoring based on vBox best practices. The Observability Score ranges from 0% to 100% and is calculated using the status of key monitoring recommendations.

Each fully addressed recommendation—where no affected resources remain—contributes to the overall score, helping track implementation progress and monitoring maturity.

## How Is It Calculated?
There are several Operations-related recommendations that affect the Observability Score, which ranges from 0% to 100%.
They are grouped into Controls that must be fully completed to earn Maximum Points and increase the Observability Score.

### Controls and Recommendations

| **Control**             | **Max Points** | **Recommendations**                                                                                                                                                          |
|--------------------------|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1. API**               | 6              | - Enable API specification static analysis to ensure compliance with your organization's API style guide                                                                      |
| **2. Availability**      | 12             | - Create an Azure Service Health alert  <br> - Setup endpoints availability monitoring <br> - Create an Azure Resource Health alert                                           |
| **3. Backup Health**     | 12             | - Switch to Azure Monitor based alerts for backup <br> - Create a Backup Health alert <br> - Create a Replication Health alert                                                 |
| **4. Container Performance** | 6         | - Monitoring addon workspace is deleted <br> - Enable Container Insights                                                                                                       |
| **5. Cosmos DB Insights**| 6              | - Enable near real-time analytics or reporting on your Azure Cosmos DB data                                                                                                   |
| **6. Database Health**   | 6              | - Increase the reliability of audit logs for Maria DB <br> - Increase the reliability of audit logs for MySQL <br> - Review server for `log_duration` turned ON <br> - Review server for bloat ratio > 80% <br> - Review server for `log_error_verbosity` set to VERBOSE <br> - Review server for `log_statement` set to ALL <br> - Enable Accelerated Logs for improved performance |
| **7. Log Alerts**        | 6              | - Repair your log alert rule <br> - Log alert rule was disabled                                                                                                                |
| **8. Network**           | 6              | - Enable Traffic Analytics to view insights into traffic patterns across Azure resources <br> - Upgrade from NSG flow log to Virtual Network flow log <br> - Configure Connection Monitor for ExpressRoute Gateway <br> - Configure Connection Monitor for ExpressRoute |
| **9. VM Health**         | 6              | - Install SQL best practices assessment on your SQL VM <br> - Enable Azure Virtual Machine Scale Set (VMSS) application health monitoring                                      |

## How to Get It

The Observability Score is part of Operations Assessment and will be calculated automatically against your infrastructure when the "Operations Features" setting is turned on at the Customer level.

<img width="380" height="386" alt="image" src="https://github.com/user-attachments/assets/82b501e3-88ec-446f-8e40-934e3590dd0f" />

## Where to See It
### Operations Recommendations Page

The first KPI on the top panel shows the current value and the change over the last 30 days for the Observability Score.

<img width="900" height="205" alt="image" src="https://github.com/user-attachments/assets/daed96e9-38e6-41d2-8f98-f36ecf394592" />

You can filter the list of recommendations by selecting the "Observability Score" scope to see only recommendations that affect the score.

Group recommendations by "Control" to see the Potential Score Increase for each Control, which shows how much it will impact the score once completed:

<img width="900" height="484" alt="image" src="https://github.com/user-attachments/assets/adac5f19-3732-4f93-9977-1dc345f917b7" />

### Main Dashboard
The dashboard contains a line chart that shows historical changes in the Observability Score value over time.
<img width="900" height="304" alt="image" src="https://github.com/user-attachments/assets/ea87fd07-850d-47f3-862b-e4b817538f73" />

