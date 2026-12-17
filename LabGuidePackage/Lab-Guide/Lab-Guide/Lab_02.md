# Lab 2 - Extend ISOC with workspace capabilities

### Estimated Duration: 20 Minutes

## Overview

Add content and UEBA on top of the workspace.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Install a solution
- Task 2: Enable a data connector
- Task 3: Deploy content with CI/CD
- Task 4: Add UEBA to Microsoft 365 E5 data

## Task 1: Install a Solution

In this task, you will install the Azure Activity solution from Content hub into your workspace.

1. Sign in to the Microsoft Defender portal at `https://security.microsoft.com` with the following values:

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. Go to **Content management** > **Content hub**.

1. In **Search**, type `Azure Activity`.

1. Select the **Azure Activity** solution. The details panel opens and shows the content it includes, for example one data connector.

1. Select **View details**, and then select **Create**.

1. On the **Basics** tab, select the Azure subscription for this lab, the resource group **Microsoft-Sentinel-Resource-Group** and the workspace **Microsoft-Sentinel-Workspace**.

1. Select **Next** until the **Review + create** tab opens. Wait for validation to complete, and then select **Create**.

1. Wait about a minute for the installation to complete. Return to **Content management** > **Content hub** and select **Refresh**. Confirm the status of **Azure Activity (2)** shows **Installed**. The **Installed** counter **(1)** at the top includes the new solution.

   ![](./media/L02-E1-T1-06-azure-activity-installed.png)

## Task 2: Enable a Data Connector

In this task, you will enable a data connector.

1. In the Defender portal, go to **Setup & configuration** > **Data management** > **Data & connectors**.

1. Select the **Connectors** tab and confirm the **Workspace** shown at the top is the workspace you created in Lab 1.

1. Select **Add a connector (1)**.

1. In **Search for content (2)**, type `Azure Activity` and select **Azure Activity (3)**.

   ![](./media/L02-E1-T2-03-add-connector-azure-activity.png)

1. In the panel that opens, select **Open connector page (1)**.

   ![](./media/L02-E1-T2-04-azure-activity-flyout.png)

1. The **Connector details** page opens in the Defender portal. Scroll to **2. Connect your subscriptions through diagnostic settings new pipeline** and select **Launch Azure Policy Assignment wizard (1)**. The **Assign policy** page opens in a new Azure portal tab.

   ![](./media/L02-E1-T2-05-connector-details-launch-wizard.png)

1. On the **Basics** tab, select the ellipsis (**...**) next to **Scope**. In the **Scope** pane, open the **Subscription** list (1) and select the Azure subscription for this lab (subscription ID <inject key="SubscriptionID"></inject>). If no subscription ID is shown, select the only subscription in the list. Then select **Select (2)**.

   ![](./media/L02-E1-T2-06-policy-scope-pane.png)

1. Confirm **Scope (1)** shows your subscription and **Policy definition (2)** shows **Configure Azure Activity logs to stream to specified Log Analytics workspace**. Leave the other values unchanged and select **Next (3)**.

   ![](./media/L02-E1-T2-07-policy-basics-scope.png)

1. On the **Parameters** tab, select the ellipsis (**...**) next to **Primary Log Analytics workspace**. In the pane that opens, open the **workspaces** list (1), select **Microsoft-Sentinel-Workspace (2)**, and then select **Select**.

   ![](./media/L02-E1-T2-08-policy-workspace-list.png)

1. Confirm **Primary Log Analytics workspace (1)** shows **Microsoft-Sentinel-Workspace**, and select **Next (2)**.

   ![](./media/L02-E1-T2-09-policy-parameters.png)

1. On the **Remediation** tab, select **Create a remediation task (1)**, and then select **Next (2)**. The task applies the policy to subscriptions that already exist.

   ![](./media/L02-E1-T2-10-policy-remediation.png)

1. On the **Managed identity** tab, keep **System assigned managed identity (1)**, select **(US) East US (2)** as the location, and then select **Review + create (3)**.

   ![](./media/L02-E1-T2-11-policy-managed-identity.png)

1. Review the assignment and select **Create (1)**. Wait for the assignment to be created.

   ![](./media/L02-E1-T2-12-policy-review-create.png)

1. In the Defender portal, go to **Setup & configuration** > **Data management** > **Data & connectors**, select the **Connectors** tab, and then select **Azure Activity**. In the details panel, confirm **Last data received** shows a date and time. The first events can take up to 30 minutes to arrive. If no date is shown yet, continue with Task 3 and check again later.

> **Note:** The connector page lists these prerequisites: read and write permissions on the workspace, and the **Owner** role on the subscription for the policy assignment.

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="273b9167-7f9f-4e12-951c-e71e52ed89eb" />

## Task 3: Deploy Content with CI/CD

In this task, you will connect an Azure DevOps repository to your workspace. You will then commit an analytics rule to the repository so that it deploys to Microsoft Sentinel automatically.

> **Note:** Each lab environment has its own tenant, so you create your own Azure DevOps organization, project and repository. Azure DevOps supports the workspace target only. Creating the first repository connection needs the **Owner** role on the workspace's resource group (subscription Owner also works) and the **Global Administrator** role in Microsoft Entra ID.

1. Open a new browser tab and go to `https://dev.azure.com`. Sign in with the same email and Temporary Access Pass that you used for the Defender portal.

1. If asked for your name and country, enter them and select **Continue**. If the **Get started with Azure DevOps** page appears, select **Continue**.

1. If you are asked to create an organization, keep the suggested organization name, select the hosting geography closest to you, select the Azure subscription for this lab as the billing subscription, and then select **Continue**.

1. On the **Create a project to get started** page, in **Project name (1)**, enter `ISOC-Sentinel-Content`, and then select **Create project (2)**.

   ![](./media/L02-E2-T1-05-create-project.png)

1. In the project, select **Repos** > **Files**. The repository is empty. Scroll down to **Initialize main branch with a README or gitignore**, keep **Add a README** selected, and select **Initialize (1)**.

   ![](./media/L02-E2-T1-06-initialize-repo.png)

1. Select the **Azure DevOps** logo at the top left to open your organization, and then select **Organization settings** at the bottom left.

1. Select **Policies**, and turn on **Third-party application access via OAuth** if it is off. The repository connection needs this policy, and it is off by default in new organizations.

1. Select **Billing**. If **Set up billing** appears, select it, select the Azure subscription for this lab, and then select **Save**. The deployment pipeline runs on Microsoft-hosted agents, and the organization gets its free Microsoft-hosted parallel job only when it is linked to an Azure subscription.

1. Return to the Defender portal tab at `https://security.microsoft.com`, go to **Content management** > **Repositories**, and then select **Add new**.

1. On the **Create new deployment connection** page, fill in the form as follows:

   - **Name (1)**: `ISOC-DevOps-Connection`
   - **Description (2)**: `Deploys the ISOC content repository to the workspace`
   - **Target (3)**: `Microsoft-Sentinel-Workspace`
   - **Source control (4)**: `AzureDevOps`. Select **Authorize**, sign in with the same email and Temporary Access Pass if asked, and accept the permissions. The page shows **Authorized**.
   - **Organization (5)**, **Project (6)** and **Repository (7)**: select the organization, and then the `ISOC-Sentinel-Content` project and repository that you created.
   - **Branch (8)**: `refs/heads/main`
   - **Content types (9)**: select **Analytics rules**.

   ![](./media/L02-E2-T1-07-create-connection-form.png)

1. Select **Create (10)**. A **Connection created** message appears. The connection adds a `.sentinel` folder with a pipeline definition to your repository and runs it once.

   > **Note:** If you see "The provided authorization code or refresh token has expired due to inactivity", select **Authorize** again and then select **Create** again.

1. In the Azure DevOps tab, select **Repos** > **Files**. Select the ellipsis (**...**) at the top right **(1)**, select **New (2)**, and then select **File (3)**.

   ![](./media/L02-E2-T1-10-new-file-menu.png)

1. In **New file name (1)**, enter `AnalyticsRules/ISOC-role-assignment-created.json`, and then select **Create (2)**.

   ![](./media/L02-E2-T1-11-new-file-name.png)

1. Paste the following analytics rule template into the editor. The rule is created disabled, so it does not raise alerts.

   ```json
   {
     "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
     "contentVersion": "1.0.0.0",
     "parameters": {
       "workspace": { "type": "String" }
     },
     "resources": [
       {
         "id": "[concat(resourceId('Microsoft.OperationalInsights/workspaces/providers', parameters('workspace'), 'Microsoft.SecurityInsights'),'/alertRules/4f3a2c1e-9b7d-4c58-a1de-5b0c7e2d9a11')]",
         "name": "[concat(parameters('workspace'),'/Microsoft.SecurityInsights/4f3a2c1e-9b7d-4c58-a1de-5b0c7e2d9a11')]",
         "type": "Microsoft.OperationalInsights/workspaces/providers/alertRules",
         "kind": "Scheduled",
         "apiVersion": "2025-09-01",
         "properties": {
           "displayName": "ISOC repo rule - role assignment created",
           "description": "Sample rule deployed from the ISOC content repository.",
           "severity": "Medium",
           "enabled": false,
           "query": "AzureActivity\n| where OperationNameValue =~ 'MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE'\n| where ActivityStatusValue =~ 'Success'",
           "queryFrequency": "PT1H",
           "queryPeriod": "PT1H",
           "triggerOperator": "GreaterThan",
           "triggerThreshold": 0,
           "suppressionDuration": "PT1H",
           "suppressionEnabled": false,
           "tactics": [ "PrivilegeEscalation" ],
           "techniques": [],
           "eventGroupingSettings": { "aggregationKind": "SingleAlert" }
         }
       }
     ]
   }
   ```

1. Select **Commit**, enter the comment `Add sample analytics rule`, and select **Commit** again.

1. Select **Pipelines**, and then select the pipeline that the connection created. It is the only pipeline in the project. A new run named **Add sample analytics rule** starts and completes in about 2 minutes. Confirm that it shows a green check mark **(1)**.

   ![](./media/L02-E2-T1-09-pipeline-runs.png)

   > **Note:** If the run fails with `No hosted parallelism has been purchased or granted`, the organization is not linked to an Azure subscription. Select **Organization settings** > **Billing**, link the Azure subscription for this lab, and then run the pipeline again.

1. Return to the Defender portal tab, go to **Content management** > **Repositories**, and select **Refresh**. Confirm that **Last deployment status** shows **Succeeded (1)**.

   ![](./media/L02-E2-T1-08-repositories-succeeded.png)

1. Go to **Investigation & response** > **Detection** > **Analytics** and confirm that **ISOC repo rule - role assignment created** is in the list with the status **Disabled**.

> **Note:** After each deployment, the pipeline commits a tracking file to the `.sentinel` folder of your repository. This is expected and does not start another deployment.

## Task 4: Add UEBA to Microsoft 365 E5 Data

In this task, you will turn on UEBA, sync Microsoft Entra ID, and connect the Microsoft 365 E5 data sources from Microsoft Defender XDR to UEBA. You will then connect the Azure Activity data source from Task 2.

> **Note:** UEBA is an optional paid Microsoft Sentinel capability and isn't included with Microsoft 365 E5. With Microsoft 365 E5, you can connect the supported Microsoft Defender XDR data sources to UEBA without ingesting that data into the workspace. UEBA writes its output to the Log Analytics workspace, and Log Analytics charges apply.

1. In the Defender portal, go to **Setup & configuration** > **Settings**.

1. Select **Microsoft Sentinel**.

1. Select **UEBA (1)**.

1. Confirm **Current selected workspace (2)** shows the workspace you created in Lab 1 (**Microsoft-Sentinel-Workspace**).

1. Toggle on **Turn on UEBA feature (3)**.

   ![](./media/L02-E2-T2-03-ueba-off.png)

1. Under **Directory services sync**, turn on **Microsoft Entra ID (1)**.

1. Confirm the directory service has a status of **Sync enabled (2)**.

   ![](./media/L02-E2-T2-07-ueba-entra-sync-enabled.png)

1. Under **2. Connect data sources**, go to **Microsoft XDR data sources**. Select the check box in the table header to select all available sources, and then select **Connect**.

   > **Note:** These Microsoft 365 E5 sources, for example **Signin Logs**, **Audit Logs** and **Device Logon Events**, don't need to be ingested into the workspace. The section is available only after a directory service shows **Sync enabled** and only when your primary workspace is selected. If the section prompts you to switch workspaces, select your primary workspace in **Current selected workspace**, and then select **Apply**.

1. Confirm that each selected source shows the status **Connected**.

1. Scroll to the table of **Microsoft Sentinel data sources**. Select the check box of **Azure Activity**, the source you connected in Task 2, and then select **Connect**.

   > **Note:** If **Azure Activity** shows **Data source is not ingested to Sentinel**, the first events have not arrived yet. Skip this step and the next one. Come back to this page and connect the source after you finish Lab 3, Tasks 1 and 2.

1. Wait a few seconds, and confirm **Azure Activity** shows the status **Connected (1)**.

   ![](./media/L02-E2-T2-09-ueba-sources-connected.png)

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="8c49a84c-b95a-42ab-b164-9056045a245f" />

## Summary

In this lab, you installed a solution from Content hub, enabled its data connector, connected an Azure DevOps repository for CI/CD deployment, and turned on UEBA with Microsoft Entra ID sync. You then connected the Microsoft 365 E5 data sources from Microsoft Defender XDR and the Azure Activity data source to UEBA.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![](./media/502.png)

## You have successfully completed the lab
