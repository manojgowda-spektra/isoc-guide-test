# Lab 7 - Security Copilot for MSSPs

### Estimated Duration: 35 Minutes

## Overview

Understand licensing and capacity, then use Security Copilot agents in Defender.

> **Note:** This lab is a review lab. Security Copilot capacity is set up for the lab before you start, with a cap. Do not create, change or delete capacity. Provisioned capacity is billed every hour while it exists. Only the capacity owner reduces or deletes it.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Review Security Copilot inclusion in Microsoft 365 E5 and E7
- Task 2: Review Security Compute Units and capacity models
- Task 3: Review MSSP access and walk through B2B access
- Task 4: Use the Security Alert Triage Agent
- Task 5: Use the Threat Intelligence Briefing Agent
- Task 6: Review the Dynamic Threat Detection Agent

## Prerequisites

- Security Copilot capacity is set up for the lab tenant before you start.
- **Owner settings** and **Usage monitoring** in Security Copilot need the **Copilot owner** role.
- The Security Alert Triage Agent and the Threat Intelligence Briefing Agent are set up before the lab by an account with the **Security Administrator** role. Where an agent is not set up in your tenant, its task is a walkthrough.
- Viewing the Security Alert Triage Agent's results needs the same Microsoft Defender permissions as the agent: **Security Copilot (read)**, **Security data basics (read)**, **Alerts (manage)**, and for email alerts **Email & collaboration metadata (read)** and **Email & collaboration content (read)**.
- Your account can open the Microsoft Defender portal and the Security Copilot portal.

## Task 1: Review Security Copilot Inclusion in Microsoft 365 E5 and E7

In this task, you will review Security Copilot inclusion in Microsoft 365 E5 and E7.

> **Important:** In Tasks 1 to 3, do not select **Change**, **Change units**, **New capacity**, **Switch capacity** or **Delete the capacity**. Capacity and its cap are set up for the lab.

1. Open a browser and go to <https://securitycopilot.microsoft.com>.

1. Sign in with your lab credentials:

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. Select the **Home menu**, and then select **Owner settings (1)**.

   ![](./media/L07-E1-T1-03-owner-settings-no-capacity.png)

   This picture shows a tenant without capacity: **Capacity name** is blank and **Security compute units** shows **Can't retrieve this information**. In this lab, the expected state is a tenant with capacity, where **Owner settings** shows the capacity name and its units, as in the next step.

   > **Note:** Some lab tenants open a **Welcome to Microsoft Security Copilot** page with **Get started (1)** instead. This means the tenant has no workspace or capacity yet. Do not select **Get started**, because the next pages lead to creating capacity. Please contact CloudLabs support at cloudlabs-support@spektrasystems.com, and read the rest of this task.

   ![](./media/L07-E1-T1-03b-welcome-get-started.png)

1. Look for the capacity. **Azure resource links** shows its **Capacity name (1)**, and **Security compute units** shows the units, for example **1 unit (2)**. The name in the picture, `isoccapacity` followed by a number, is an example. Your capacity name and resource group differ.

   ![](./media/L07-E1-T1-03c-owner-settings-capacity.png)

   > **Note:** A capacity named **Default Security Copilot Capacity** appears instead only when Security Copilot inclusion is enabled through Microsoft 365 E5 and E7. Microsoft describes it as the automatically created inclusion capacity.

   If **Capacity name** is blank and **Security compute units** shows **Can't retrieve this information**, or if the portal opens a **Create a Security capacity** dialog instead, the tenant has no capacity yet. Select **Cancel (1)**, do not create capacity, and contact CloudLabs support at cloudlabs-support@spektrasystems.com. Note which one you see, and then read the rest of this task.

   ![](./media/L07-E1-T1-04-create-capacity-dialog.png)

1. Read the inclusion rule from Microsoft Learn: customers with Microsoft 365 E5 and E7 get 400 Security Compute Units (SCUs) each month for every 1,000 paid user licenses, up to 10,000 SCUs each month, at no additional cost. Example: 400 user licenses give 160 SCUs a month. SCU allocations reset monthly and do not roll over.

1. Note these points from the same Learn page:

   - The Default Security Copilot Capacity cannot be modified and is shared by all users and experiences in the tenant.
   - UI cost values shown for this capacity are informational only, not charges.
   - Usage beyond the included SCUs will be throttled at a future date. Microsoft will give 30 days' notice before an option to buy more SCUs on a pay-as-you-go basis becomes available.
   - Agents are not turned on automatically. An organization must set them up.

   Learn more: [Security Copilot inclusion in Microsoft 365 E5 and E7](https://learn.microsoft.com/en-us/copilot/security/security-copilot-inclusion)

## Task 2: Review Security Compute Units and Capacity Models

In this task, you will review Security Compute Units and capacity models.

> **Note:** This task needs capacity. If Task 1 showed no capacity, **Usage monitoring** is empty or not available. Read the steps and the Learn pages, and continue with Task 3.
>
> If the capacity exists but nobody has used Security Copilot yet, the dashboard shows **No usage to show** and the filter list is empty. Ask a question in Security Copilot (select **Home** and send one prompt), wait a few minutes, and then reload the page. Usage can take several minutes to appear.

1. In the Security Copilot portal, select the **Home menu**, and then under **Owner**, select **Usage monitoring**.

1. The dashboard opens on a tab named after your capacity **(1)**. Review **Provisioned units used (2)**, for example **0.58 of 1 unit** in the last hour, and the **Workspace using this capacity (3)**. The chart below shows the units used over the last 24 hours.

   ![](./media/L07-E1-T2-02-usage-monitoring-dashboard.png)

   > **Note:** The workspace shown here is a Security Copilot workspace that uses this capacity. It is not the ISOC workspace (**Microsoft-Sentinel-Workspace**) from Lab 1.

1. Scroll down to the table, and review these columns: **Session ID**, **Date**, **Units used**, **Initiated by**, **Category**, **Type**, **Copilot experience** and **Plugins used**.

1. Select the filter button **(4)** in the previous picture. In the **Filters** pane, review the available filters **(1)**: **Copilot experience**, **Users**, **Plugins used**, **Type** and **Category**. Select one filter, for example **Type** > **Manual**, select **Apply 1 filter**, and then select the filter button again and select **Reset all** to clear it.

   ![](./media/L07-E1-T2-04-usage-filters.png)

1. Review the capacity models described on Microsoft Learn:

   - **Provisioned capacity:** SCUs set up in advance (minimum one SCU), refreshed every full billing hour. Unused SCUs expire at the end of the hour. Billed per hour.
   - **Overage capacity:** SCUs consumed as used, with a maximum limit or unlimited. Billed on usage.
   - **Microsoft 365 E5 and E7 inclusion:** the Default Security Copilot Capacity from Task 1.

1. Read the SCU charge rule: generally available and public preview capabilities are charged, and private preview capabilities are not.

   Learn more: [Security Compute Units and capacity](https://learn.microsoft.com/en-us/copilot/security/security-compute-units-capacity) and [Manage usage of Security Compute Units](https://learn.microsoft.com/en-us/copilot/security/manage-usage)

## Task 3: Review MSSP Access and Walk Through B2B Access

In this task, you will review MSSP access for Security Copilot and walk through B2B access. Your lab tenant plays the customer: you review how to invite a partner analyst as a guest.

Lab 6, Task 1 explains how GDAP, Microsoft Entra B2B and Azure Lighthouse work. Here, focus on what is different for Security Copilot: which tenant's SCUs each method uses.

> **Note:** The B2B part of this task is a walkthrough. You open the invitation form and review it, but you do not add a role or send the invitation. Inviting a guest needs the **Guest Inviter** or **User Administrator** role, and assigning a Microsoft Entra role during the invite needs the **Privileged Role Administrator** role.

1. Review the three access methods and which tenant's SCUs each one uses:

   | Method | Whose SCUs are used |
   | --- | --- |
   | GDAP (recommended) | Customer tenant |
   | B2B collaboration | Customer tenant |
   | Azure Lighthouse | Partner (MSSP) tenant |

1. Review GDAP. An MSSP registered as a Cloud Solution Partner (CSP) sends a GDAP request and asks for the **Security Reader** and **Security Operator** roles. The customer approves it. The MSSP puts the approved permissions on a security group. The customer then adds the requested role to a Security Copilot role, for example **Security Operator** to **Copilot contributor**. This is done in Partner Center and with a real CSP relationship, so you review it here and do not perform it.

1. Review Azure Lighthouse. Lighthouse gives delegated access to Azure resources, including Microsoft Sentinel. Learn lists Microsoft Sentinel and NL2KQL Sentinel as supported plugins, and lists Defender XDR, Entra, Intune and Purview as not supported. Onboarding uses an Azure Resource Manager template that the customer deploys for each subscription. You review this method and do not deploy a template.

1. Walk through B2B access in your lab tenant. Go to <https://entra.microsoft.com> and sign in with the same lab credentials.

1. Go to **Entra ID** > **Users** > **All users**.

1. Select **New user** > **Invite external user**.

1. On the **Basics** tab, enter the guest email address **(1)** and a display name **(2)**. Use a test address such as `partner@contoso.com`. The invitation is not sent in this lab. Leave the other fields as they are.

   ![](./media/L07-E1-T3-07-invite-external-user-basics.png)

1. On the **Assignments** tab, review **+ Add role (1)**. Do not add a role. Assigning a Microsoft Entra role while inviting needs the **Privileged Role Administrator** role.

   ![](./media/L07-E1-T3-08-invite-assignments-add-role.png)

1. Select the **Review + invite** tab, and review the settings. Do not select **Invite**. Select **X** to close the **Invite external user** pane.

1. Review what happens after a real invitation. After you select **Invite**, Microsoft Entra sends the partner an email invitation, and the partner accepts it. An administrator then assigns the roles the partner needs, for example **Security Reader** or **Security Operator**. The partner signs in at <https://securitycopilot.microsoft.com> and uses the tenant switch to reach the customer tenant. The partner can also add ?tenantId= and the customer tenant ID to the end of the portal address. In this lab, the customer tenant ID is <inject key="TenantID"></inject>.

Learn more: [Grant MSSPs access to Microsoft Security Copilot](https://learn.microsoft.com/en-us/copilot/security/grant-access-external-users)

## Task 4: Use the Security Alert Triage Agent

In this task, you will use the Security Alert Triage Agent. This is the Security Copilot agent. Microsoft Perception has a separate Triage Agent, which you review in Lab 8.

> **Note:** The Security Alert Triage Agent was previously named Phishing Triage Agent. Tenants that are not in the preview still show it as **Phishing Triage Agent**. The agent is in preview: email and collaboration alerts are generally available, and cloud and identity alerts are in preview. If the agent is set up in your tenant, do the steps. Otherwise, read them as a walkthrough.
>
> To set up the agent for email alerts, a tenant needs Security Copilot capacity, Microsoft Defender for Office 365 Plan 2, the **Defender for Office 365** workload activated in Microsoft Defender unified RBAC, **Monitor reported messages in Outlook** turned on with a reported message destination, the **Email reported by user as malware or phish** alert policy turned on, and the built-in **Auto-Resolve** alert tuning rule for that alert turned off. Setup needs the **Security Administrator** role. A user account that signs in with a Temporary Access Pass cannot be the agent's identity.

1. Go to <https://security.microsoft.com> and sign in with your lab credentials:

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. In the left menu, select **Security Copilot** > **Agents**. If the menu has no **Security Copilot** item, read the rest of this task as a walkthrough.

1. Under **Agents in use**, find **Security Alert Triage Agent** (tenants that are not in the preview show it as **Phishing Triage Agent**), and then select **Go to agent**. If neither name is under **Agents in use**, the agent is not set up in your tenant. Read the rest of this task as a walkthrough. Do not select **Set up** on any agent.

1. On the agent page, review the performance metrics. Select an activity in the **Recent activity** list to see the agent's investigation and its verdict in natural language. If **Recent activity** is empty, the agent has not triaged an alert yet. It runs only when a new supported alert is created, for example when a user reports an email as phishing. Read this step and the next one, and continue.

1. Select **See full agent workflow** to see the graphical view of how the agent reached the verdict.

1. Select **Investigation & response** > **Incidents & alerts** > **Incidents**, and look for the **Security Alert Triage Agent** card above the queue. Select **Manage agent** on the card to return to the agent page.

1. Do not select **Pause**, **Remove** or **Edit agent**. Managing the agent needs the **Security Administrator** role.

Learn more: [Security Alert Triage Agent in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/security-alert-triage-agent) and [Deploy AI agents in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/security-copilot-agents-defender)

## Task 5: Use the Threat Intelligence Briefing Agent

In this task, you will use the Threat Intelligence Briefing Agent.

> **Note:** The agent needs Security Copilot capacity and is set up before the lab by an account with the **Security Administrator** role. If it is not set up for your account, read the steps as a walkthrough.

1. In the Defender portal, select **Threat intelligence** > **Overview**.

1. Look at the Threat Intelligence Briefing Agent card. If it shows **Set up agent (1)**, as in the picture, the agent is not set up yet. Do not select it, and read the rest of this task as a walkthrough. If it shows **No access**, the agent is not set up for your account. Read the rest of this task as a walkthrough.

   ![](./media/L07-E2-T2-02-briefing-agent-no-access.png)

   > **Note:** If the **Overview** page has no Threat Intelligence Briefing Agent card, select **Threat intelligence** > **Threat analytics** and use the **Threat Intelligence Briefing Agent** banner at the top of that page. It has the same **Run agent** and **View full brief** buttons.

1. Find the **Executive summary by Threat Intelligence Briefing Agent** card **(1)**, and then select **Run agent (2)** to generate the latest briefing. The card shows **Available** with the time of the last run. **View full brief** stays unavailable until the run finishes. A run can take several minutes. If it is still **In progress**, continue with **Manage agent** below and check **Activity**. If **View full brief** is already available, you can open the existing brief instead of running the agent.

   ![](./media/L07-E2-T2-03-briefing-agent-card.png)

1. When it finishes, select **View full brief**. A side panel opens with a threat summary and technical analysis.

1. In the panel, review the actively exploited vulnerabilities and how they could affect the organization.

1. Select **Manage agent**, and then select **View agent activity**. The Security Copilot portal opens at **Activity**.

1. Select the latest report, and then select **View activity** to see the activity map of the steps the agent took.

1. Optional: select the thumbs up or thumbs down icon to leave feedback.

Learn more: [Threat Intelligence Briefing Agent in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/threat-intel-briefing-agent-defender)

## Task 6: Review the Dynamic Threat Detection Agent

In this task, you will review the Dynamic Threat Detection Agent.

> **Note:** This agent is in public preview. Unlike most public preview capabilities, it is free during the preview. It starts to use SCUs when it becomes generally available. It is always on and needs no setup.

1. In the Defender portal, go to the **Alerts** page at <https://security.microsoft.com/alerts>.

1. Select **Add filter**, select **Service/detection sources**, and look for **Security Copilot** in the list. Alerts from this source come from the Dynamic Threat Detection Agent. If **Security Copilot** is not in the list, the agent has not raised an alert in this tenant yet. This is expected in a new tenant.

1. If a **Security Copilot** alert exists, select its title and do the next step. Otherwise, go to the last step of this task.

1. Review the summary, the mapped MITRE ATT&CK techniques and the recommended actions on the alert page. These are AI-generated, so check them before you act.

1. Write down how a Dynamic Threat Detection alert (natural language summary, mapped MITRE ATT&CK techniques, recommended actions) differs from an alert created by a rule-based detection.

Learn more: [Dynamic Threat Detection Agent](https://learn.microsoft.com/en-us/defender-xdr/dynamic-threat-detection-agent)

## Summary

In this lab, you reviewed how Security Copilot is included with Microsoft 365 E5 and E7, how Security Compute Units and capacity models work, and how an MSSP can get access through GDAP, B2B and Azure Lighthouse. You then reviewed the Security Alert Triage Agent, the Threat Intelligence Briefing Agent and the Dynamic Threat Detection Agent in Defender. You did not create or change any capacity.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![](./media/502.png)

## You have successfully completed the lab
