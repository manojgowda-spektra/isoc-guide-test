# Lab 4 - Case management and workbooks

### Estimated Duration: 40 Minutes

## Overview

Work incident and generic cases, configure the generic case template with a custom field, a custom status and an SLA policy, and build and manage a workbook.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Work an incident case
- Task 2: Work a generic case
- Task 3: Configure the generic case template with a custom field, a custom status and an SLA policy
- Task 4: Create a workbook
- Task 5: Manage the workbook

## Task 1: Work an Incident Case

In this task, you will work an incident case.

1. Open a browser and go to the Microsoft Defender portal at `https://security.microsoft.com`.

1. Sign in with the following credentials.

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. Select **Cases (1)**, and then select the **Incident (2)** tab.

   ![](./media/L04-E1-T1-01-cases-list.png)

   > **Note:** The `ISOC-Lab-Test-Incident` analytics rule that you created in Lab 3, Task 1 (Create an analytics rule that raises a test alert) raises the incident case for this task. If the list shows **No incident cases found**, remove the **Priority score** filter, because the lab cases have a low priority score. If there is still no case, go to **Microsoft Sentinel** > **Configuration** > **Analytics**, select `ISOC-Lab-Test-Incident`, select **Disable**, and then select **Enable**. The incident case appears within a few minutes. If no case appears after 5 minutes, continue with Task 2 and come back to this task later.

1. Select the `ISOC-Lab-Test-Incident` case (1). The analytics rule that you created in Lab 3 raised it.

   ![](./media/L04-E1-T1-01b-select-case.png)

   > **Note:** If several cases have this name, select the first one. If a tour called **Overview** opens on the case page, close it with **X**. If the **Copilot** pane opens on the right, close it.

1. At the top right of the case, select **Manage case (1)** (the pencil icon). If you do not see the pencil icon, select the **More actions** menu (the three dots), and then select **Manage case**.

   ![](./media/L04-E1-T1-02-case-page.png)

1. In **Assigned to (1)**, select **Me** from the **Suggested** list, and then select **Save (2)**.

   ![](./media/L04-E1-T1-03-manage-case-pane.png)

1. Under the case name, open the **Status (1)** list and select **Open (2)**. The change saves as soon as you select it.

   ![](./media/L04-E1-T1-05-status-list.png)

1. Open the **Severity (1)** list and select **Medium (2)**.

   ![](./media/L04-E1-T1-04b-severity-list.png)

1. In the left pane, select **Comments & Attachments (1)**. On the **Comments (2)** tab, enter `Triage started in lab.` and select **Send (3)**.

   ![](./media/L04-E1-T1-04-comments-attachments.png)

1. Open the classification list (1) next to the assignee, point to **Benign Positive (2)**, and then select **Security Testing (3)**.

   ![](./media/L04-E1-T1-07-classification-list.png)

   > **Note:** Each classification opens a list of determinations. Status and classification values can vary by tenant configuration. Use the values your tenant offers. In the legacy incident page, the same kind of classification appears under **Informational, expected activity**.

1. Open the **Status** list and select **Closed**. In the **Closing notes (1)** dialog, enter `Resolved during lab.` and select **Save (2)**.

   ![](./media/L04-E1-T1-06-closing-notes-dialog.png)

## Task 2: Work a Generic Case

In this task, you will work a generic case.

1. In the Defender portal, select **Cases (1)**, and then select **Generic (2)**.

   ![](./media/L04-E1-T2-01-generic-tab.png)

   > **Note:** The first time you open the **Generic** tab, a **Welcome to Cases** pop-up can appear. Select **Got it**.

1. Select **Create (1)**. In **Case name (2)**, replace the default text **New case** with `Lab 04 generic case`, and then select **Save** at the bottom of the pane.

   ![](./media/L04-E1-T2-02-create-generic-case-pane.png)

1. Select the check box (1) of the new case.

   ![](./media/L04-E1-T2-02b-generic-select-case.png)

1. In the toolbar, select the **More actions (1)** menu (the three dots), and then select **Manage case (2)**. If your window is wide, **Manage case** is already in the toolbar.

   ![](./media/L04-E1-T2-02c-generic-manage-case-menu.png)

1. In **Assigned to (1)**, select **Me**. In **Priority (2)**, select **Medium**. In **Status (3)**, select **Open**.

   ![](./media/L04-E1-T2-03-generic-manage-case-pane.png)

1. In **Tags (1)**, enter `lab04` and press **Enter**. Then select **Save (2)**.

   ![](./media/L04-E1-T2-03b-generic-tags-save.png)

1. In the case list, select the case name `Lab 04 generic case` to open it. If a tour called **Overview** opens, close it with **X**. If the **Copilot** pane opens on the right, close it.

1. On the **Summary (1)** tab, enter a comment such as `Work item created in lab.` in the comments area (2) and select **Send (3)**.

   ![](./media/L04-E1-T2-04-generic-case-summary.png)

1. In the activity feed on the **Summary** tab, confirm that your comment (1) and the tag, assignment, priority and status changes (2) are listed.

   ![](./media/L04-E1-T2-05-activity-feed.png)

## Task 3: Configure the Generic Case Template with a Custom Field, a Custom Status and an SLA Policy

In this task, you will configure the case template for generic cases. A case template holds the custom fields, custom statuses and SLA policies for one case type, such as incident cases or generic cases. You open case templates from **Case management settings** on the **Cases** page. You add a custom field, a custom status and an SLA policy, and then check the SLA timer and the custom field on a new case.

> **Note:** SLA policies are supported only in the single-tenant Microsoft Defender portal (`https://security.microsoft.com`). They are not supported in multitenant environments, such as the Microsoft Defender multitenant portal.

1. Make sure that the browser address bar shows `security.microsoft.com` and not `mto.security.microsoft.com`.

1. Select **Cases**. At the top right, select **More actions (1)** (the three dots), and then select **Case management settings (2)**.

   ![](./media/L04-E1-T3-00-cases-management-settings-link.png)

1. Select the **Generic (1)** tab. The **Custom fields** page of the generic case template opens.

   ![](./media/L04-E1-T3-01-case-management-settings.png)

1. Select **Create**.

1. In **Field name (1)**, enter `Customer ID`. In **Field type (2)**, leave **Text Field** selected, and then select **Save (3)**.

   ![](./media/L04-E1-T3-02-create-custom-field-pane.png)

1. Confirm that `Customer ID` (1) appears in the list with the type **String**.

   ![](./media/L04-E1-T3-02b-custom-field-listed.png)

1. In the left menu, select **Custom statuses**. Under the **New** category, select **Add custom status**.

1. Enter `Awaiting triage`, select the check mark next to the field, and then select **Save** at the bottom of the page. Confirm that `Awaiting triage` is listed under **New**.

1. In the left menu, select **SLA Management (1)**, and then select **Create (2)**.

   ![](./media/L04-E1-T3-03-sla-management-list.png)

1. On the **Policy name** step, enter `Lab 04 Time to resolve` in **Policy name (1)** and `Time from New to Closed` in **Description (2)**, and then select **Next (3)**.

   ![](./media/L04-E1-T3-04-sla-wizard-policy-name.png)

1. On the **Start & end criteria** step, set the start condition to **Status (1)** **Equals (2)** **New (3)**. The value list has check boxes: select the value, and then select **Apply**.

   ![](./media/L04-E1-T3-05-sla-wizard-start-criteria.png)

1. Set the end condition to **Status (1)** **Equals (2)** **Closed (3)**, and select **Apply**. **Next** stays unavailable until both conditions are set. If the window is small, select the arrow next to **Start criteria** to collapse it, so that **End criteria** moves up. Select **Next**.

   ![](./media/L04-E1-T3-05b-sla-wizard-end-criteria.png)

1. On the **Pause criteria** step, leave the defaults and select **Next (1)**.

   ![](./media/L04-E1-T3-06-sla-wizard-pause-criteria.png)

1. On the **Timers** step, keep **Apply the same time limit to all cases (1)** selected. In **Exceeded SLA after (minutes) (2)**, enter `60`. Select **Next (3)**.

   ![](./media/L04-E1-T3-07-sla-wizard-timers.png)

1. On the **Recalculate** step, review the options and select **Next (1)**.

   ![](./media/L04-E1-T3-08-sla-wizard-recalculate.png)

1. On the **Review & create** step, check the summary: **Start criteria** shows **Status is New**, **End criteria** shows **Status is Closed**, and **Timers** shows **exceeded after 60 minutes**. Select **Create (1)**.

   ![](./media/L04-E1-T3-08b-sla-wizard-review-create.png)

1. The **Confirmation** step shows **Policy created successfully**. Select **Done (1)**.

   ![](./media/L04-E1-T3-08c-sla-wizard-confirmation.png)

1. Select **Cases**, select the **Generic** tab, and select **Create**. In **Case name**, enter `Lab 04 SLA check`, and then select **Save**.

1. In the case list, scroll to the right to the column **SLA: Lab 04 Time to resolve (1)**. The column fills in after about a minute, so select **Refresh** until the new case shows the time left, for example `59 min left` **(2)**. A case whose status is not **New**, such as `Lab 04 generic case`, stays empty.

   ![](./media/L04-E1-T3-09-sla-column.png)

1. Select the check box of `Lab 04 SLA check`, and then select **Manage case** in the toolbar or in the **More actions** menu. In **Customer ID**, enter `CUST-001`, and then select **Save**.

1. In the case list, scroll to the right to the **Customer ID** column and confirm that it shows `CUST-001` for `Lab 04 SLA check`.

## Task 4: Create a Workbook

In this task, you will create a workbook.

1. In the Defender portal, select **Microsoft Sentinel (1)** > **Threat management (2)** > **Workbooks (3)**. If **Threat management** is closed, select it to expand it.

   ![](./media/L04-E2-T1-00-workbooks-navigation.png)

   The **Workbooks** page opens on the **My workbooks (1)** tab.

   ![](./media/L04-E2-T1-01-workbooks-list.png)

1. Select **Add (1)**, and then select **Add workbook (2)**.

   ![](./media/L04-E2-T1-02-add-menu.png)

1. Select **Edit (1)**. The button appears about 15 seconds after the workbook opens.

   ![](./media/L04-E2-T1-03-new-workbook-editor.png)

1. The new workbook already contains a sample query chart. Select the pencil icon (**Edit**) above the chart (1) to open its query editor.

   ![](./media/L04-E2-T1-03b-edit-section-pencil.png)

1. In the query editor, make sure **Data source (1)** is **Logs (Analytics)**, **Resource type (2)** is **Log Analytics** (the list can show it as `microsoft.operationalinsights/workspaces`), and **Resource (3)** is **Microsoft-Sentinel-Workspace**, the workspace that you noted in Lab 1.

   ![](./media/L04-E2-T1-05-query-editor.png)

1. Enter a simple query (1), for example `SecurityAlert | summarize count() by AlertSeverity`, and select **Run Query (2)**.

   ![](./media/L04-E2-T1-06-query-run.png)

1. Select **Apply Changes (1)** at the top of the query editor.

   ![](./media/L04-E2-T1-06b-apply-changes.png)

1. Select **Done Editing (1)**.

   ![](./media/L04-E2-T1-04-done-editing.png)

1. Select **Save (1)** in the toolbar.

   ![](./media/L04-E2-T1-07-save.png)

1. In the **Save Workbook** dialog, enter the title (1) `Lab 04 Workbook`, select **Microsoft-Sentinel-Workspace** in **Workspace (2)**, and confirm that **Location (3)** shows the workspace region (**East US** in this lab), and then select **Save (4)**. The location fills in after a few seconds. If it stays empty, select **East US**.

   ![](./media/L04-E2-T1-08-save-workbook-dialog.png)

1. A **Saved successfully** message appears. In the left navigation, select **Microsoft Sentinel** > **Threat management** > **Workbooks**, and confirm that `Lab 04 Workbook` **(2)** is listed on the **My workbooks (1)** tab.

   ![](./media/L04-E2-T1-08-workbook-listed.png)

## Task 5: Manage the Workbook

In this task, you will manage the workbook.

1. On the **Workbooks** page, select the **My workbooks (1)** tab, select **Lab 04 Workbook (2)**, and then select **View saved workbook (3)** in the details pane.

   ![](./media/L04-E2-T2-01-view-saved-workbook.png)

1. In the toolbar, select **Refresh (1)** to refresh the data.

   ![](./media/L04-E2-T2-02-saved-workbook.png)

   > **Note:** Some visualizations display only in the Azure portal. If a visualization does not display, select **Open in Azure** in the workbook toolbar.

1. Select **Auto refresh: Off (1)**, and select **5 minutes (2)**.

   ![](./media/L04-E2-T2-03-auto-refresh-menu.png)

1. Confirm that the button now reads **Auto refresh: 5 minutes (1)**. Auto refresh is off by default and turns off again when you close the workbook.

   ![](./media/L04-E2-T2-04-auto-refresh-5-minutes.png)

1. Select **Save As**. In the **Save Workbook** dialog, enter the title (1) `Lab 04 Workbook Copy`, select **Microsoft-Sentinel-Workspace** in **Workspace (2)**, confirm that **Location (3)** shows the workspace region (**East US** in this lab), and select **Save (4)**.

   ![](./media/L04-E2-T2-05-save-as-dialog.png)

1. The copy opens, and the breadcrumb shows **Lab 04 Workbook Copy (1)**.

   ![](./media/L04-E2-T2-06-save-as-saved.png)

1. In the left navigation, select **Microsoft Sentinel** > **Threat management** > **Workbooks**, and confirm that both `Lab 04 Workbook` and `Lab 04 Workbook Copy` **(2)** are listed on the **My workbooks (1)** tab.

   ![](./media/L04-E2-T2-06b-both-workbooks-listed.png)

1. Select the `Lab 04 Workbook Copy` row **(1)** in the list, and then select **Delete (2)** in the details pane.

   ![](./media/L04-E2-T2-07-details-pane-delete.png)

1. Select **Yes (1)** to confirm.

   ![](./media/L04-E2-T2-07b-delete-confirm.png)

1. Confirm that only `Lab 04 Workbook` **(2)** remains on the **My workbooks (1)** tab.

   ![](./media/L04-E2-T2-07c-only-original-remains.png)

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="3a827bb7-5e81-4f49-9cf2-561ff225b947" />

## Summary

In this lab, you worked an incident case and a generic case, configured the generic case template with a custom field, a custom status and an SLA policy in the single-tenant Defender portal, and created and managed a workbook.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![](./media/502.png)

## You have successfully completed the lab
