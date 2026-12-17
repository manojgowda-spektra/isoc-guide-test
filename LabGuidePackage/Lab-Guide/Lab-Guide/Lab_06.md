# Lab 6 - Multitenant management for MSSPs

### Estimated Duration: 45 Minutes

## Overview

As an MSSP analyst, you review how your tenant gets delegated access to customer tenants, add tenants to the Microsoft Defender multitenant portal, and then triage, hunt, and distribute detections across them from one place.

This lab uses the MSSP tenant, which is the tenant you sign in to with the values below. A customer tenant is used only if one is provided with your lab environment that has a Microsoft Entra B2B or GDAP relationship with your MSSP account. If you have no customer tenant, work with your own tenant as the only tenant in the portal. The steps that need a second tenant are marked.

- MSSP tenant username: <inject key="AzureAdUserEmail"></inject>
- MSSP tenant Temporary Access Pass: <inject key="AzureAdUserPassword"></inject>
- MSSP tenant ID: <inject key="TenantID"></inject>
- Customer tenant sign-in (only if one is provided with your lab environment): use the customer tenant admin email, password, and tenant ID.

> **Note:** If the MSSP tenant ID above is blank, find it in the Microsoft Entra admin center (`https://entra.microsoft.com`) under **Entra ID** > **Overview** > **Properties** > **Tenant ID**.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Review GDAP, Microsoft Entra B2B and Azure Lighthouse
- Task 2: Review governance relationships
- Task 3: Add a tenant
- Task 4: Create a tenant group
- Task 5: Manage incidents, alerts and cases across tenants
- Task 6: Run a multitenant advanced hunting query
- Task 7: Distribute content with a distribution profile

## Task 1: Review GDAP, Microsoft Entra B2B and Azure Lighthouse

In this task, you will review the access methods for multitenant management: granular delegated admin privileges (GDAP), Microsoft Entra B2B collaboration, and Azure Lighthouse.

> **Note:** The steps that check the customer tenant (the guest access check, the Partner Center check, and the customer tenant sign-in) need a customer tenant. If none is provided, read them and continue with Task 2.

1. Read the access model for multitenant management:

   - For Microsoft Defender data, you need GDAP, Microsoft Entra B2B, or a governance relationship (Task 2).
   - GDAP covers Defender data only. Microsoft Sentinel does not support GDAP at this time.
   - Access to Microsoft Sentinel data goes through Microsoft Entra B2B or a governance relationship.
   - To run cross-tenant queries on Microsoft Sentinel data, for example with the `workspace()` operator in advanced hunting and analytics rules, you must set up Azure Lighthouse.

1. In a browser, go to `https://myaccount.microsoft.com/organizations` and sign in to the MSSP tenant with <inject key="AzureAdUserEmail"></inject> and <inject key="AzureAdUserPassword"></inject>.

1. Under **Organizations** > **Other organizations you collaborate with**, check that the customer tenant is in the list. This shows guest (B2B) access.

1. Go to `https://partner.microsoft.com/commerce/granularadminaccess/list` and check whether the customer appears under **Customers**. This shows GDAP access. If your lab tenant is not enrolled as a Microsoft partner, Partner Center shows a sign-up or access message, or an empty list. Close the tab and continue.

1. Go to `https://security.microsoft.com/?tid=` followed by the MSSP tenant ID (<inject key="TenantID"></inject>) to confirm you can sign in to the MSSP tenant portal. Then open the customer tenant portal in the same way with the customer tenant ID, and confirm you can sign in.

1. Write down which access method (B2B or GDAP) your lab uses for the customer tenant. If you have no customer tenant, write **None**.

## Task 2: Review Governance Relationships

In this task, you will review governance relationships, which let the MSSP tenant manage access to a customer tenant without guest accounts.

> **Note:** Governance relationships are generally available. Relationship expiration and renewal, and multi-tier relationships, are in preview. A governance relationship needs two tenants. In a lab with one tenant, you review the pages and options, but you cannot complete a request. Do not send or approve a request.

1. Read the model. A governance relationship is a directional connection between two Microsoft Entra tenants. The governing tenant (the MSSP) manages access. The governed tenant (the customer) grants access.

1. Read the three steps. The governed tenant sends an invitation, the governing tenant creates and sends an access request, and the governed tenant approves the request. Users in the MSSP tenant keep their own accounts. No local admin or B2B guest accounts are created in the customer tenant.

1. Check the requirements. Both tenants need at least one Microsoft Entra ID P1 license, and at least one Microsoft 365 E5 license or Microsoft Sentinel enabled in Microsoft Defender.

1. Check the roles. The MSSP tenant user needs the **Tenant Governance Relationship Administrator** role. The customer tenant user who sends the invitation needs the **Tenant Governance Administrator** role.

1. In the multitenant portal (`https://mto.security.microsoft.com`), select **System**, and then select **Delegated access**. The **Relationships** tab opens. It reads **No existing connections** until a relationship exists.

   > **Note:** If the page shows an access or permission message, your lab account does not have the **Tenant Governance Relationship Administrator** role. Read the remaining steps, and then continue with Task 3.

1. Read where invitations are turned on. The **Enable invitations** setting belongs to the customer (governed) tenant. The customer admin turns it on in the customer tenant's Defender portal (`https://security.microsoft.com`) under **System** > **Permissions** > **Delegated access**. It is off by default. If you see this toggle in your tenant, do not change it.

1. Find **Send relationship request**. Do not select it. The MSSP sends this request only after the customer tenant has sent an invitation. In the customer tenant, an admin selects **Send invitation** under **System** > **Permissions** > **Delegated access** and enters the tenant ID of the governing (MSSP) tenant: <inject key="TenantID"></inject>.

1. Select the **Templates** tab. The list reads **No existing templates**. Select **Create access template**. Note the fields: **Template name**, **Template description**, and under **Add assignments**, **Select roles** and **Select group**. Select **Close** without saving.

1. Read how the request is approved. In the customer tenant's Defender portal, an admin goes to **System** > **Permissions** > **Microsoft XDR permissions**, reviews the pending request from the governing tenant, and selects **Approve** or **Reject**. This lab does not create a request, so read this step only.

1. Read the security group rule. Only security groups with `SecurityEnabled` set to true and `IsAssignableToRole` set to true, and that are not Microsoft 365 groups, can be used in a template.

1. Read how Sentinel access is given. Security groups in the template appear in the customer tenant as remote tenant groups. You assign them to Defender unified RBAC roles or to Azure resources in the customer tenant.

## Task 3: Add a Tenant

In this task, you will add a tenant.

> **Note:** Your own tenant is listed with the other tenants you can add. A separate customer tenant appears only if one is connected to your lab environment.

1. Open a browser window and go to `https://mto.security.microsoft.com`.

1. Sign in to the MSSP tenant with <inject key="AzureAdUserEmail"></inject> and <inject key="AzureAdUserPassword"></inject>.

1. If a **Welcome to multi-tenant management** page or card opens, select **Take me there** or **Close**. The **Multi-tenant view settings** page opens and lists **My private group**.

1. Select **My private group (1)**, and then select **Edit (2)** in the pane that opens.

   ![](./media/L06-E2-T1-04-private-group-pane.png)

1. Select **Add tenants from current cloud (1)**.

   ![](./media/L06-E2-T1-05-private-group-edit.png)

1. In the **Add tenants** pane, select your tenant (1) (or the customer tenant, if one is listed) in the list, and then select **Add tenants from current cloud (2)**. The pane lists only tenants that are not in the group yet. If it shows **No tenants to add**, every tenant you can reach is already in the group. Select **Close** and continue.

   ![](./media/L06-E2-T1-06-add-tenants-from-current-cloud.png)

1. Wait until the **Tenants** count of **My private group** changes.

1. Select **Show navigation** and check that the multitenant navigation (1) now shows **Home**, **Cases**, **Incidents & alerts**, **Hunting**, **Microsoft Sentinel**, **Multi-tenant management**, **SOC optimization**, and **System**.

   ![](./media/L06-E2-T1-08-multitenant-navigation.png)

## Task 4: Create a Tenant Group

In this task, you will create a tenant group.

1. Go to `https://mto.security.microsoft.com` and sign in with <inject key="AzureAdUserEmail"></inject>.

1. In the left navigation menu, select **Multi-tenant management**, and then select **Tenant groups**.

1. Note **My private group (1)**. You cannot delete this group.

   > **Note:** If **Create tenant group** shows **You don't have permission to create a new tenant group**, the lab account needs the **Security Administrator** or **Security Operator** role, or the unified RBAC **Security / manage** permission. Please contact CloudLabs support at cloudlabs-support@spektrasystems.com.

1. Select **Create tenant group (2)**.

   ![](./media/L06-E2-T2-03-tenant-groups-list.png)

1. For the name (1), enter `Customers-<inject key="DeploymentID" enableCopy="false"/>`.

1. For the description (2), enter `Lab 06 customer tenants`.

1. Under **Select the tenants for the group**, select the tenant you added (3).

1. Select **Create tenant group (4)**.

   ![](./media/L06-E2-T2-04-create-tenant-group-pane.png)

1. Check that the new group (1) appears in the list with the group type **Shared**.

   ![](./media/L06-E2-T2-05-tenant-group-created.png)

1. Switch the view: select the **Switch view (1)** icon at the top right of the multitenant portal, select the **Tenant groups (2)** tab, and then select the group you created (3).

   ![](./media/L06-E2-T2-06-switch-view-tenant-groups.png)

1. Check that the portal shows data only from tenants in that group. If the view does not change, continue with Task 5. The next tasks do not depend on it.

## Task 5: Manage Incidents, Alerts and Cases Across Tenants

In this task, you will manage incidents, alerts and cases across tenants.

> **Note:** In the multitenant portal, incident cases are in preview and are the recommended way to manage incidents across tenants. The legacy incident pages are still available. These steps need cases and alerts in your tenant. Complete Lab 3 first if the lists are empty.

1. In the multitenant portal (`https://mto.security.microsoft.com`), select **Cases**. If a welcome message opens, select **Got it**.

1. Scroll right and check the **Tenant (1)** and **Tenant ID (2)** columns. They show which tenant each case comes from.

   ![](./media/L06-E3-T1-02-cases-tenant-columns.png)

1. Select a case (select its checkbox), and then select **Manage case** on the toolbar.

1. In the **Manage case** pane, you can change the case name, status, priority, assignee (**Assigned to**), tags, due date, and description. Add a tag (1) to the case, and then select **Save (2)**.

   ![](./media/L06-E3-T1-04-manage-case-pane.png)

1. Select **Incidents & alerts**, and then select **Alerts**. If the list is empty, select **Reset all** to clear the default status filter. The Lab 3 alert was resolved in Lab 4.

1. Select the check box of the alert, and then select **Manage alerts (1)** (the pencil icon) on the toolbar. In the **Manage alerts** pane **(2)**, review what you can set: **Status**, **Assign to**, **Classification** and **Comment**.

   ![](./media/L06-E3-T1-06-manage-alert-pane.png)

1. In **Comment (1)**, enter `Reviewed from the multitenant portal (Lab 06)`, and then select **Save (2)**. If more than one alert is listed, you can select several alerts and manage them together.

   ![](./media/L06-E3-T1-07-manage-alerts-comment.png)

   > **Note:** You can set status, classification, and comments for alerts from different tenants at once, but you can assign alerts only from the same tenant.

1. Select **Cases**.

1. Check the **Tenant** and **Tenant ID** columns. Search, sort, or filter the list by tenant.

1. Select a case to review its details in the preview pane.

1. To create a generic case, select **+ Create**. In the **Create case** pane, select the tenant (1), enter a **Case name** (2) such as `Lab 06 multitenant case`, and select **Save (3)**.

   ![](./media/L06-E3-T1-10-create-case-pane.png)

## Task 6: Run a Multitenant Advanced Hunting Query

In this task, you will run a multitenant advanced hunting query.

1. In the multitenant portal, select **Hunting**, and then select **Advanced hunting**. If a dialog or banner opens, such as the guided hunting or Copilot dialog, close it or select **Not now**.

1. In the query editor, enter the following query:

   ```kusto
   SecurityAlert
   | take 10
   ```

   > **Note:** Lab tenants have no onboarded devices, so this query reads **SecurityAlert**, a Microsoft Sentinel table. The Microsoft Defender XDR tables, such as `DeviceEvents`, return **0 items** here.

1. Select the tenant selector, which reads **All tenants, All workspaces** by default. The **Tenant scope** pane opens.

1. In the **Tenant scope** pane, select your tenant (1) and, if it is listed, the customer tenant. If a tenant has more than one workspace, select **Edit selection** and choose the workspace.

1. Select **Apply (2)**.

   ![](./media/L06-E3-T2-03-tenant-selector-pane.png)

1. Select **Run query (1)**.

1. Review the results. A message (2) reads **All 1 tenant queries completed successfully**, where the number is the count of tenants in scope. The query runs in each tenant on its own, and the results are combined in one table. You should see up to 10 rows per tenant. If the tenant has no alerts, the query completes with **0 items**.

   ![](./media/L06-E3-T2-04-query-results.png)

1. Find the **TenantName** column (3) and check which tenant each row comes from. When the query covers multiple workspaces, the **TenantId** column shows the workspace ID instead of the tenant ID.

1. Read the limit: a multitenant query returns at most 50,000 records in total, shared across the tenants queried.

1. Read the Azure Lighthouse requirement: to run cross-tenant queries on Microsoft Sentinel data, for example with the `workspace()` operator, you must set up Azure Lighthouse. Read this only. Do not set it up in this lab.

## Task 7: Distribute Content with a Distribution Profile

In this task, you will distribute content with a distribution profile.

> **Note:** A custom detection rule must exist in the source (MSSP) tenant. Your lab account cannot create a rule from Microsoft Defender XDR tables such as `DeviceEvents`, so this task uses the **SecurityAlert** table. The query returns rows only if the `ISOC-Lab-Test-Incident` rule from Lab 3 has raised at least one alert.

1. Go to `https://security.microsoft.com` and sign in to the MSSP tenant.

1. Select **Investigation & response** > **Hunting** > **Custom detection rules**. If a rule named `ISOC-Lab06-<inject key="DeploymentID" enableCopy="false"/>` already exists, skip the rule creation steps and continue with the step that opens **Content distribution**.

1. Select **Investigation & response** > **Advanced hunting**, and enter the following query:

   ```kusto
   SecurityAlert
   | where AlertName startswith "ISOC-Lab-Test"
   | project TimeGenerated, AlertName, AlertSeverity, SystemAlertId
   ```

1. Select **Run query**.

1. Select **Create detection rule**.

   > **Note:** The rule wizard opens when you use the `SecurityAlert` query above. If you used a Microsoft Defender XDR table instead, the **Can't save detection rule** dialog shown below opens. Select **OK (1)**, and run the `SecurityAlert` query again.

   ![](./media/L06-E3-T3-05-cant-save-detection-rule.png)

1. On the **General** page, enter the following values, keep the query, and select **Next**:

   - **Detection name**: `ISOC-Lab06-<inject key="DeploymentID" enableCopy="false"/>`
   - **Rule Description**: enter a short description
   - **Frequency**: keep the default, **Continuous (NRT)**
   - **Severity**: **Low**
   - **MITRE ATT&CK**: optional, leave it empty

1. On the **Alert settings** page, set **Alert title** to `ISOC Lab 06 test alert`, enter a description, and select **Next**.

1. Keep the defaults on **Incident settings**, **Automated actions**, and **Scope**, and select **Next** on each page.

1. On **Review and create**, select **Submit**. The portal returns to **Advanced hunting**.

1. Go to `https://mto.security.microsoft.com`, select **Multi-tenant management**, and then select **Content distribution**.

1. Select **Create** to open the **Create content distribution profile** wizard.

1. On the **Details** tab, enter the name `Profile-<inject key="DeploymentID" enableCopy="false"/>` and a description such as `Lab 06 content distribution profile`. Select **Next**.

1. On the **Assign tenants** tab, select **Add tenant** > **From tenant list**, select your tenant **(1)** or the customer tenant, and select **Add (2)**. Select **Next**.

   ![](./media/L06-E3-T3-12-assign-tenants-pane.png)

1. On the **Select content type** tab, all content types are selected by default. Clear all except **Custom detection rules**, and select **Next**.

1. On the **Custom detection rules** tab, select **Add content**. In **Search**, enter `ISOC-Lab06`, select the rule `ISOC-Lab06-<inject key="DeploymentID" enableCopy="false"/>` **(1)**, and select **Add to distribution profile (2)**.

   ![](./media/L06-E3-T3-13-select-detection-rules-pane.png)

   > **Note:** Endpoint security policies can be distributed only if the tenant uses Microsoft Defender for Endpoint. This lab distributes a custom detection rule only.

1. On the **Device groups** tab, keep **Single scope** selected, and then select **Next**.

1. On the **Summary** tab, review the details. Leave **Sync all authorized tenants** selected.

1. Select **Submit**. The portal returns to the **Content distribution** list and shows **Submitted success**.

1. Check that the new profile (1) appears in the distribution profiles list.

1. Check the **Last sync result** column (2). A result of **Successful** means the rule was copied. If the result is **Partially successful** or **Failed**, select it to read the errors. The common cause is missing permission to create custom detection rules in the target tenant.

   ![](./media/L06-E3-T3-18-profile-list.png)

1. Go to `https://security.microsoft.com`, and select **Investigation & response** > **Hunting** > **Custom detection rules**. Check that the distributed rule is listed. When the target is your own tenant, the copy has **(1)** after its name. In a customer tenant, sign in to that tenant's portal to check.

## Summary

In this lab, you reviewed delegated access with GDAP, Microsoft Entra B2B, Azure Lighthouse, and governance relationships, added your tenant (and a customer tenant, if one was provided) to multitenant management, created a tenant group, managed incidents, alerts, and cases across tenants, ran an advanced hunting query across tenants, and distributed a custom detection rule with a distribution profile.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![](./media/502.png)

## You have successfully completed the lab
