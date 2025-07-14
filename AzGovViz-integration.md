## What is AzGovViz?
Azure Governance Visualizer(**AzGovViz**) is a PowerShell based script that iterates through your Azure Tenant's Management Group hierarchy, starting from the root Management Group down to the Subscription, Resource Group and Resource level. It collects data from various Azure APIs including Azure ARM, Microsoft Graph and Storage. [Learn more](https://github.com/JulianHayward/Azure-MG-Sub-Governance-Reporting)

**vBox** integrates execution of AzGovViz tool and presents it's output as a recommendations to improve your Operational Excellence.

At current moment following **recommendations** could be potentially triggered as part of "Operations" pillar in vBox:

* Review deprecated built-in policies
* Review Orphaned Custom Policy definitions
* Review Orphaned Role assignments
* Review Orphaned Custom PolicySet definitions
* Review Deprecated Custom PolicySet definition
* Review Orphaned Custom Role Definitions
* Review Owner permissions assignments to Service Principal
* Review custom Policy definition(s) built-in Policy rule parity
* Enable authorization for Management Group creation
* Check expired secrets and certificates 
* Review orphaned Managed Identities
* Review external service principals

Also list of azure resources(**inventory**) to further review:
* Policy inventories
	* "Policy assignments"
	* "Custom Policy definitions"
	* "Custom PolicySet definitions"
* RBAC inventories
	* "Custom Role definitions"
	* "Classic Administrators"
	* "Role Assignment Entries"
	* "Roles for Assignments"
	* "Owner Assignments notGroup"
	* "UserAccessAdmin notGroup"
	* "Guests with High permissions"
* MS Entra ID and Management Groups inventory
	* "AAD SPs type=ManagedIdentity"
	* "AAD SPs type=Application"
	* "External AAD SPs type=App"
	* "Management Groups"


To enable this integration please complete steps below:

## Grant Application permissions

*  Navigate by common URL to application consent https://login.microsoftonline.com/common/adminconsent?client_id=1af8d16a-5882-47e0-a5f6-c1035ee5b398. 

After succesful login to your organisation you will see Application Consent approval window: 
![image](https://github.com/user-attachments/assets/5e2abffe-ade7-4fcb-b21a-09fde5b58b11)

*  Click **Accept** to grant consent to vBox Application.

## Grant Management Group permission
vBox needs read-only acces to a root management group in your tenant, please assign "Reader" role to  "Vbox Advanced Data Reader"  Service Principal created after accepting consent on a step [Grant Application permissions](https://github.com/VIAcode/vBox/wiki/Enable-AzGovViz-integration#grant-application-permissions)  on a root management group scope.

To assign the "Reader" role to a user or group at the Root Management Group level in Azure, follow these steps:

**Prerequisites:**

*   Ensure you have the necessary permissions to assign roles at the Root Management Group level. By default, no one has access to the Root Management Group. Microsoft Entra Global Administrators can elevate their access to gain the required permissions.
    

**Steps:**

1.  _Note:_ Elevating access grants the User Access Administrator role at the root scope, allowing you to manage all Azure subscriptions and management groups. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin?utm_source=chatgpt.com)
    
    *   Sign in to the Azure portal as a Global Administrator.
        
    *   Navigate to **Microsoft Entra ID** (formerly Azure Active Directory).
        
    *   In the left-hand menu, select **Properties**.
        
    *   At the bottom of the **Properties** page, click on **Access management for Azure resources**.
        
    *   Toggle the **Elevate access to manage all Azure subscriptions and management groups** setting to **Yes**.
        
    *   Confirm the elevation when prompted.
        
2.  _Note:_ Each directory has a single top-level management group called the Root Management Group, which allows for the application of global policies and Azure role assignments at the directory level. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview?utm_source=chatgpt.com)
    
    *   In the Azure portal, search for and select **Management Groups**.
        
    *   If the Root Management Group is not visible, you may need to request access or ensure that it has been created.
        
3.  _Note:_ Assigning the Reader role at the Root Management Group level grants read-only access to all resources within the directory
    
    *   In the **Management Groups** blade, select the **Root Management Group** (often named "Tenant root group").
        
    *   Click on **Access control (IAM)** from the left-hand menu.
        
    *   Click on the **Role assignments** tab to view existing assignments.
        
    *   Click on **Add** and select **Add role assignment**.
        
    *   In the **Role** dropdown, select **Reader**.
        
    *   In the **Assign access to** dropdown, choose **User, group, or service principal**.
        
    *   Click on **Select members** and search for the "Vbox Advanced Data Reader" Service Principal.
        
    *   Select the desired user or group and click **Select**.
        
    *   Click **Review + assign** to finalize the role assignment.

By following these steps, you can assign the "Reader" role to a user or group at the Root Management Group level in Azure, providing them with read-only access to all resources within your directory.

> [!IMPORTANT]  
>Changes may take up to 10 minutes to apply, as some time is required for granted permissions to take effect across your entire Azure environment.
