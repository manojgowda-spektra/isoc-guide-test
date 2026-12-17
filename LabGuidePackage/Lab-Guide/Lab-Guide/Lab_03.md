# Lab 3 - Automation rules and playbooks

### Estimated Duration: 30 Minutes

## Overview

Automate a response with an integration profile, a playbook generated from natural language and an automation rule.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Create an analytics rule that raises a test alert
- Task 2: Configure an integration profile
- Task 3: Generate the playbook
- Task 4: Create an automation rule and run the playbook

## Task 1: Create an Analytics Rule That Raises a Test Alert

In this task, you will create an analytics rule that raises a test alert. A new tenant has no alerts, so the rule raises one on demand. Each alert from this rule creates an incident, which appears as an incident case under **Cases** > **Incident**. You use the same incident case in Lab 4, Task 1 (Work an incident case).

1. In the Microsoft Defender portal at `https://security.microsoft.com`, go to **Microsoft Sentinel** > **Configuration** > **Analytics**.

1. Select **Create (1)** > **Scheduled query rule (2)**.

   ![](./media/L03-E1-T1-02-create-menu.png)

1. On the **General** tab, enter the name `ISOC-Lab-Test-Incident` (1), set **Severity (2)** to **High**, and select **Next: Set rule logic (3)**.

   ![](./media/L03-E1-T1-03-wizard-general.png)

   ![](./media/L03-E1-T1-04-wizard-general-severity.png)

1. In **Rule query (1)**, enter `AzureActivity | take 1`.

   ![](./media/L03-E1-T1-05-wizard-rule-logic.png)

1. Select **View query results**, confirm that the query returns at least one row, and then return to the wizard. If no rows are returned, the Azure Activity data from Lab 2, Task 2 (Enable a data connector) has not arrived yet. Wait 10 minutes and check again before you save the rule.

1. Under **Query scheduling**, set **Run query every (1)** to **5 hours** and **Lookup data from the last (2)** to **5 hours**.

   ![](./media/L03-E1-T1-06-wizard-query-scheduling.png)

1. Select **Next** to move through the wizard, and keep the default **Incident settings** so that each alert creates an incident. On **Review + create**, when **Validation passed** appears, select **Save**.

1. Confirm that **ISOC-Lab-Test-Incident (1)** appears in the **Analytics** list with the status **Enabled (2)**.

   ![](./media/L03-E1-T1-01-analytics-active-rules.png)

> **Note:** The rule runs as soon as you save it and raises its first alert within about 5 to 10 minutes, but only when the `AzureActivity` table already has rows. To run the rule again later, select it in the **Analytics** list, select **Disable**, and then select **Enable**.

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="c7fe7bd7-ad01-4471-b09f-fb5f9b65aa0f" />

## Task 2: Configure an Integration Profile

In this task, you will configure an integration profile for Microsoft Graph.

1. Open a browser and go to the Azure portal at `https://portal.azure.com`.

1. Sign in with the following credentials.

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. In the Azure portal, go to **Microsoft Entra ID** > **Manage** > **App registrations**.

1. Select **New registration**, enter the name **Graph Integration**, and select **Register**. The app **Overview** page opens.

1. On the app **Overview** page, copy the **Application (client) ID** into Notepad. You use it later in this task.

1. Go to **Manage** > **Certificates & secrets** > **Client secrets**.

1. Select **New client secret**, enter a **Description**, keep the default **Expires** value, and select **Add**.

   > **Note:** Paste the secret into Notepad only for this task. Do not save the Notepad file or capture the secret in a screenshot, and clear it after you create the integration profile. The Microsoft Graph integration profile uses a client secret. In production, use a short expiry, store the secret in an approved vault, and rotate it.

1. Copy the client secret **Value** into Notepad right away. You cannot read it again after you leave the page.

1. Go to **Manage** > **API permissions**, and select **Add a permission** > **Microsoft Graph** > **Application permissions**.

1. Search for **SecurityAlert**, select **SecurityAlert.ReadWrite.All**, and select **Add permissions**.

1. Select **Grant admin consent for** *your tenant name*, and then select **Yes**.

   > **Note:** Granting admin consent for a Microsoft Graph application permission needs the Global Administrator or Privileged Role Administrator role in Microsoft Entra ID. If the button is unavailable, your account does not have one of these roles, and the playbook test in Task 3 cannot write the comment. Learn more: [Grant tenant-wide admin consent to an application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent)

1. Confirm that **SecurityAlert.ReadWrite.All** is listed under **Microsoft Graph / Application** and that the status is **Granted for** your tenant.

   > **Note:** The playbook in Task 3 writes a comment on the alert. **SecurityAlert.Read.All** is not enough for that, so use **SecurityAlert.ReadWrite.All**.

1. Open a new tab and go to the Microsoft Defender portal at `https://security.microsoft.com`. If asked, sign in with the following credentials.

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. In the left menu, select **Microsoft Sentinel** > **Configuration** > **Automation**. If an **Introducing native, AI-powered automation** dialog opens, select **Close**.

1. Select the **Integration profiles (1)** tab, and then select **Create (2)**.

   ![](./media/L03-E1-T2-02-automation-create-menu.png)

1. Keep **Predefined provider integrations** selected, select the **Microsoft Graph (1)** provider, and select **Next**.

   ![](./media/L03-E1-T2-03-integration-profile-provider.png)

1. On the **Name and authentication** page, enter the following values.

   | Field | Value |
   | --- | --- |
   | **Integration name (1)** | `Graph Integration` |
   | **Description (2)** | `Integration with Microsoft Graph APIs` |
   | **Client ID (3)** | The Application (client) ID you copied |
   | **Client secret (4)** | The client secret Value you copied |

   ![](./media/L03-E1-T2-04-integration-profile-name-auth.png)

1. Select **Next** to open the **Summary** page, check the values, and then select **Create**. Confirm that **Graph Integration** appears in the **Integration profiles** list.

1. Clear the client secret from Notepad.


## Task 3: Generate the Playbook

In this task, you will generate the playbook.

1. On the **Automation** page, select the **Playbooks (1)** tab.

   ![](./media/L03-E2-T1-01-playbooks-tab.png)

1. At the top right of the page, select **Create (1)** > **Generated playbook (2)**.

   ![](./media/L03-E2-T1-02-create-generated-playbook-menu.png)

1. Enter a name for the playbook, for example `Alert-Enrichment-Playbook` (1), keep **Input type** set to **Alert**, and select **Continue (2)**. An embedded Visual Studio Code environment opens with the playbook generator. Close the welcome dialog if it appears, and wait about 30 seconds for the editor to load.

   ![](./media/L03-E2-T1-03-create-generated-playbook.png)

1. The session starts in **Plan mode (1)**. In the chat (2), describe the playbook. For example, enter: `Create a playbook that triggers on a high severity alert. Read the alert and add a short summary of the alert as a comment.`

   ![](./media/L03-E2-T1-05-cline-plan-mode.png)

1. If the generator asks to fetch documentation URLs, approve the request.

1. If the generator reports a missing integration profile, select **Add integration profile** at the top of the editor. You can also select **Save** > **Save and close**, create the profile on the **Integration profiles** tab, and then open the playbook again.

1. Review the plan and the flow diagram. If you need changes, describe them in the chat.

1. When the plan is right, switch to **Act mode**: select **Act** at the bottom of the chat pane, or follow the instructions in the chat.

1. Wait for the generator to produce the Python code and the documentation, including the flow diagram.

1. When the generator asks you to save a file (**Playbook.py**, **Documentation.md** or **PlaybookTests.json**), select **Save** and approve the request. This can happen more than once.

1. When the generator asks you to run an execution test, select **Approve** and **Run execution test**.

1. When the generator asks for an alert ID, get one from the Defender portal. Open a second tab, go to **Cases** > **Incident**, open the `ISOC-Lab-Test-Incident` incident case, select **Artifacts** > **Alerts**, open the alert, and copy the **Alert ID**. It starts with `sn`. Paste it in the chat, and select **Proceed with test**.

   > **Note:** If no `ISOC-Lab-Test-Incident` incident case exists yet, go to **Microsoft Sentinel** > **Configuration** > **Analytics**, select `ISOC-Lab-Test-Incident`, select **Disable**, and then select **Enable**. Wait 5 to 10 minutes for the incident case to appear. If the **Incident** list shows **No incident cases found**, remove the **Priority score** filter.

1. Wait for the test to finish, and then select **Finalize** if it is offered. The generator reports that the playbook task is completed **(1)**.

   ![](./media/L03-E2-T1-playbook-task-completed.png)

   > **Note:** If the test fails with an authorization error, the Microsoft Graph permission might still be taking effect. Microsoft Graph permission updates can take up to two hours. Select **Save** > **Save and close** to keep the playbook, continue with Task 2, and run the test again later from the **Playbooks** tab. Learn more: [Generate playbooks using AI in the Microsoft Defender portal](https://learn.microsoft.com/en-us/defender-xdr/siem-defender-generate-playbooks)

1. Review the generated code and documentation. To preview the documentation in Markdown, press **Ctrl + Shift + V**.

1. At the top right of the editor, select **Save (1)** and then **Save and close (2)**. The playbook is created in an inactive state.

   ![](./media/L03-E2-T1-12-save-menu-save-and-close.png)

> **Note:** Generating and testing takes about 10 to 15 minutes. Selecting **Save** in the chat saves only the current step. Use **Save** > **Save and close** at the top right of the editor to save the playbook.

## Task 4: Create an Automation Rule and Run the Playbook

In this task, you will create an automation rule that runs the playbook when a high severity alert is created.

1. On the **Automation** page in the Defender portal, select the **Automation rules (1)** tab, and then select **Create (2)** > **Automation rule (3)**.

   ![](./media/L03-E1-T3-01b-create-menu-automation-rule.png)

1. Keep **Rule type** set to **Enhanced rule**, and enter the rule name `ISOC-Enhanced-Alert-Rule` (1). Only enhanced rules offer the enhanced alert trigger, which runs a generated playbook when a new alert matches the rule conditions.

   ![](./media/L03-E1-T3-02-create-automation-rule-empty.png)

1. For the trigger, select **When alert is created (1)**.

   ![](./media/L03-E1-T3-03-automation-rule-trigger-options.png)

1. Keep **Workspaces** and **Sentinel Scope** as they are. By default they include all workspaces and all available and future Sentinel scopes.

1. Under **Conditions**, select **Add**, and set **Alert Severity** **Equals** **High**. Scroll the value list to find **High**.

1. Under **Action**, select **Run generated playbook (1)** and choose **Alert-Enrichment-Playbook** (2). The playbook shows an **Inactive** badge. Select **Activate playbook (3)** below it.

   ![](./media/L03-E2-T2-02-rule-action-run-generated-playbook.png)

1. In the **Review generated playbook** dialog, select **Activate anyway (1)**.

   ![](./media/L03-E2-T2-03-activate-playbook-dialog.png)

1. Keep **Status** set to **Active**, and select **Create**. **Create** stays unavailable until the selected playbook is active.

1. Reload the page and confirm that the rule **(1)** appears in the **Automation rules** list with the status **Active (2)**.

   ![](./media/L03-E1-T3-05-automation-rule-listed.png)

   > **Note:** The list can show 0 items right after you create the rule. Reload the page to see it.

1. Wait for a new high severity alert. The rule runs for every new high severity alert. If you do not want to wait for the 5-hour schedule of `ISOC-Lab-Test-Incident`, go to **Microsoft Sentinel** > **Configuration** > **Analytics**, select `ISOC-Lab-Test-Incident`, select **Disable**, and then select **Enable**. A new incident case appears within about 5 to 10 minutes.

1. Go to **Cases** > **Incident**. If the list shows **No incident cases found**, select **X** on the **Priority score** filter, because the lab cases have a low priority score. Confirm that a new `ISOC-Lab-Test-Incident` case **(1)** is listed with the priority score **1 (2)**.

   ![](./media/L03-cases-list-priority-filter-removed.png)

1. Open the newest `ISOC-Lab-Test-Incident` incident case, and select **Artifacts** > **Activities (1)**. Confirm that the row **Run Playbook (2)** with the type **Playbook run (3)** is present.

   ![](./media/L03-E2-T2-01-case-activities-run-playbook-live.png)

## Summary

In this lab, you configured a Graph integration profile, generated a playbook from natural language, created an enhanced automation rule that runs the playbook and confirmed that the playbook ran.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![](./media/502.png)

## You have successfully completed the lab
