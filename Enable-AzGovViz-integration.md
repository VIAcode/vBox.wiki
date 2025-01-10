## What is AzGovViz?
Azure Governance Visualizer(**AzGovViz**) is a PowerShell based script that iterates through your Azure Tenant's Management Group hierarchy, starting from the root Management Group down to the Subscription, Resource Group and Resource level. It collects data from various Azure APIs including Azure ARM, Microsoft Graph and Storage.

**vBox** integrates execution of AzGovViz tool and presents it's output as a recommendations to improve your Operational Excellence.

To enable this integration please complete steps below:

## Grant Application permissions [Customer]

1. Login to vBox application.
After first log-in to vBox you will see Application Consent approval window: 
<img width="442" alt="Consent After" src="https://github.com/user-attachments/assets/36d83425-a49b-4d9b-a5c9-0312670a7206" />

2. Click **Approve** to grant consent to vBox Application.

## Grant Management Group pemrissions [Customer]
vBox needs read-only acces to a root management group in your tenant, please assign "Reader" role to vBox Service Principal on a root management group scope.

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
        
    *   Click on **Select members** and search for the user or group you wish to assign the role to.
        
    *   Select the desired user or group and click **Select**.
        
    *   Click **Review + assign** to finalize the role assignment.

By following these steps, you can assign the "Reader" role to a user or group at the Root Management Group level in Azure, providing them with read-only access to all resources within your directory.

## Enable feature in vBox [MSP Engineer]
 *  Go to Customer Profile page
 *  Click on **Subscription Plan** wizard's step
 *  In the **"Operations"** section of the selected plan check the "Include AzGovViz" checkbox.
 *  Click **Complete** button 

<img width="1512" alt="image" src="https://github.com/user-attachments/assets/185c802e-cdd8-4def-b447-09380a5c32b1" />

