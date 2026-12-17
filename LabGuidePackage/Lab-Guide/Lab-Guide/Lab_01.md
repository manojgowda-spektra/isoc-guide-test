# Lab 1 - Introduction to ISOC

### Estimated Duration: 30 Minutes

## Overview

Understand what Integrated Security Operations Center (ISOC) in Microsoft Defender is, who can use it and what it costs, then create the ISOC workspace.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Explore ISOC advantages and release status
- Task 2: Check eligibility and prerequisites
- Task 3: Compare built-in and workspace-dependent capabilities
- Task 4: Review data ingestion and billing
- Task 5: Create the workspace
- Task 6: Verify the workspace

## Task 1: Explore ISOC Advantages and Release Status

In this task, you will explore the ISOC advantages and learn which ISOC capabilities are generally available (GA) and which are in preview.

1. On the taskbar, select **Search**, type `Edge`, and open **Microsoft Edge**.

1. If Microsoft Edge shows first-run screens, select **Start without your data**, and then continue through the remaining screens without importing data until a new tab opens.

1. In the address bar, go to `https://security.microsoft.com`. Sign in with the following values. Enter the email and select **Next**, and then enter the Temporary Access Pass to sign in.

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. If a **Save your password?** prompt appears, select **Not now**. When **Stay signed in?** appears, select **Yes**.

1. In Microsoft Edge, open a new tab and go to `https://learn.microsoft.com/en-us/defender-xdr/isoc-overview`. The page **ISOC in Microsoft Defender** opens.

1. Read the **ISOC advantages** section. Note the three advantages: **Integrated security operations**, **Value from Microsoft 365 investments**, and **Path for agentic security**.

1. In the **Value from Microsoft 365 investments** advantage, read how eligible customers get included retention for Defender data and can bring in more data through more than 500 data connectors.

   > **Note:** ISOC core capabilities are generally available. The full breadth of SIEM capabilities, including up to 90 days of included retention for Defender data, is in preview. The generally available core capabilities include case management, playbooks, workbooks, UEBA, ISOC workspace creation, and third-party data ingestion. The overview page can still describe the 30 days of included retention from an earlier preview phase.

1. Open a second tab and go to `https://learn.microsoft.com/en-us/defender-xdr/integrated-security-operations-data-billing-retention`. In the **90-day retention** section, note the date from which eligible customers receive up to 90 days of included retention for supported Microsoft Defender data.

1. On the same page, note which tables are marked **(Preview)**, for example `BehaviorEntities` and `BehaviorInfo`.

## Task 2: Check Eligibility and Prerequisites

In this task, you will check eligibility and prerequisites.

1. Return to the ISOC overview tab and read the **Who can use ISOC?** section.

1. Write down the plans that are eligible: Microsoft Defender Suite, Microsoft 365 E5, or Microsoft 365 E7.

1. Read the paragraph about existing Microsoft Sentinel deployments. Note that existing Microsoft Sentinel customers are not moved to ISOC automatically.

1. Read the **Prerequisites** section. Note that you need an active, eligible license, and an Azure subscription with the required permissions to create an ISOC workspace.

1. Open a new tab and go to `https://learn.microsoft.com/en-us/defender-xdr/onboard-isoc-workspace`. In **Prerequisites**, note the required roles: the **Security Administrator** role in Microsoft Entra ID, and on the Azure subscription either unconditional **Owner**, or **User Access Administrator** and **Microsoft Sentinel Contributor**.

## Task 3: Compare Built-In and Workspace-Dependent Capabilities

In this task, you will compare built-in and workspace-dependent capabilities.

1. On the ISOC overview tab, scroll to **ISOC capabilities** and find the table with the columns **Capability**, **ISOC workspace required**, and **Learn more**.

1. List the capabilities where **ISOC workspace required** is **No**: Case management, Natural-language playbook generation, Enhanced automation rule, and SOC optimization.

1. List the capabilities where it is **Yes**: User and Entity Behavior Analytics (UEBA), Threat intelligence, and Azure and third-party security data.

1. Note that **Content hub** and **CI/CD** show **Depends on deployment target**. Supported Defender-level content can be deployed at tenant scope without a workspace. Workspace-level deployments need an ISOC or Microsoft Sentinel workspace.

1. In the Defender portal tab, select **Microsoft Sentinel** > **Content management** > **Content hub** and confirm the page opens. You will use it in Lab 2.

## Task 4: Review Data Ingestion and Billing

In this task, you will review data ingestion and billing.

1. Go to the data, retention, and billing tab you opened earlier.

1. Read **How data is handled**. Native Microsoft Defender data is available in the Defender experience and does not need to be ingested into an ISOC workspace.

1. In **Microsoft security data**, list the supported sources: Defender for Endpoint, Defender for Office 365, Defender for Identity, Defender for Cloud Apps, Defender for Cloud, and Microsoft Entra.

1. Read **Additional Microsoft and non-Microsoft security data**. Note that an ISOC workspace is required to ingest it through more than 500 data connectors, and that it is billed separately from the data included with the ISOC benefit.

1. Read **Threat intelligence ingestion**. Note that it is free for ISOC customers through all ingestion methods.

1. Read **Extend Microsoft Defender data retention**. Note that extended retention starts at 180 days and additional charges apply.

1. For current plan prices, use the **Microsoft 365 E5 for Enterprise** and **Microsoft 365 Security Enterprise Plans** links in the **Licensing and pricing** section of the ISOC overview.

## Task 5: Create the Workspace

In this task, you will create the ISOC workspace in the Microsoft Defender portal.

1. In the Microsoft Defender portal at `https://security.microsoft.com`, confirm you are signed in as <inject key="AzureAdUserEmail"></inject>.

1. Go to **Setup & configuration** > **Settings** > **Microsoft Sentinel** > **SIEM workspaces**.

   > **Note:** The **SIEM workspaces** page can show an **Opt in to ISOC** button. Do not select **Opt in to ISOC**. Opting in is meant for existing Microsoft Sentinel deployments. It converts all Microsoft Sentinel workspaces in the tenant to ISOC, and it is permanent and cannot be undone. Learn more: [Transition an existing Microsoft Sentinel deployment to ISOC](https://learn.microsoft.com/en-us/azure/sentinel/transition-existing-sentinel-deployment)

1. Select **More actions** (**...**) **(1)**, and then select **Create workspace (2)**.

   ![](./media/L01-T5-01-create-workspace-menu.png)

1. In **Subscriptions**, select the Azure subscription for this lab (subscription ID <inject key="SubscriptionID"></inject>). The portal checks your permissions on the subscription.

   > **Note:** If the permissions check fails, your lab account is missing a required Azure role. Please contact CloudLabs support at cloudlabs-support@spektrasystems.com.

1. After the permissions check succeeds, review **Workspace details**. Confirm that the resource group is **Microsoft-Sentinel-Resource-Group**, the workspace is **Microsoft-Sentinel-Workspace**, and the region is **East US**. Do not change the defaults. Later labs use these names.

   > **Note:** If your setup shows different values, write them down and use them wherever the guide says `Microsoft-Sentinel-Workspace` or **East US**.

1. In the **Connect Microsoft Sentinel to Defender** pane, select **Connect (1)**.

   ![](./media/L01-T5-02-create-workspace-panel.png)

1. Wait for provisioning to finish. It usually takes one to a few minutes. The setup shows **Creating resources**, **Deploying Microsoft Sentinel** and then **Connecting the workspace**.

1. When the **Your trial is ready** dialog appears, select **Close (1)**.

   ![](./media/L01-T5-03-trial-ready.png)

## Task 6: Verify the Workspace

In this task, you will verify that the workspace is connected to the Defender portal.

1. In the Defender portal, go to **Setup & configuration** > **Settings** > **Microsoft Sentinel** > **SIEM workspaces**.

1. Confirm the new workspace (1) is listed on the **SIEM workspaces** page.

1. Confirm the **Status (2)** column shows **Connected**.

   ![](./media/L01-E2-T2-02-siem-workspaces-connected.png)

1. Optionally, open the Azure portal at `https://portal.azure.com`, search for **Log Analytics workspaces**, and confirm a workspace with the same name (1) exists in the resource group shown in the setup (2). The list can also show other workspaces.

   ![](./media/L01-E2-T2-03-azure-log-analytics-workspaces.png)

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="cdb56a55-62e1-47b1-8a9a-761737b053c5" />

## Summary

In this lab, you completed the following:

- Reviewed the ISOC advantages, release status and eligibility.
- Compared built-in and workspace-dependent capabilities.
- Reviewed data ingestion, retention and billing.
- Created the ISOC workspace **Microsoft-Sentinel-Workspace** and confirmed that it is connected on the **SIEM workspaces** page.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![](./media/502.png)

## You have successfully completed the lab
