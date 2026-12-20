# Lab 2 - Automate detection, response and case management

### Estimated Duration: 70 Minutes

## Overview

> **Scenario:** "No analyst should be enriching Fabrikam alerts by hand at 3 AM, and Fabrikam wants proof that we meet the 4-hour SLA." - SOC lead, Contoso MSS

Fabrikam closes 62% of its 1,100 monthly alerts without investigation, and its average time to acknowledge is 9 hours. In this lab, you play an attacker who has a foothold in Fabrikam's Azure subscription. While the attacker stages the attack, you build the automation that enriches every depot NSG alert without an analyst: a Microsoft Graph integration profile, a playbook generated from plain language, and an automation rule. Then the attacker opens Fabrikam's depot network to the internet, the detection from Lab 1, Task 8 fires, and you confirm the automated response and contain the attack. In the second half, you set up the case template that measures Fabrikam's 4-hour SLA, work the incident case to closure, open a generic case for Fabrikam's follow-up request, and build the weekly report that Contoso MSS shares with Fabrikam. In Lab 3, Fabrikam's IT manager asks you to stop alerting on approved changes, so you tune this detection and add a faster response on Fabrikam's devices.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Stage the attack
- Task 2: Configure the Microsoft Graph integration profile
- Task 3: Generate the playbook from natural language
- Task 4: Create an automation rule and launch the attack
- Task 5: Verify the response and contain the attack
- Task 6: Configure the case template for Fabrikam
- Task 7: Work the depot NSG incident case
- Task 8: Open a generic case for Fabrikam's request
- Task 9: Build and manage the Fabrikam weekly security report workbook

## Task 1: Stage the Attack

In this task, you will act as an attacker who has stolen the credentials of a Fabrikam administrator. First, you confirm that Azure activity reaches the workspace, so that the detection from Lab 1, Task 8 can see the attack. Then you create Fabrikam's depot network security group (NSG), the target of the attack. You add the malicious rule at the end of Task 4, once the automation is ready. The NSG is not attached to any network or VM, so nothing is exposed.

1. In Microsoft Edge on the lab VM, switch to the Defender portal tab (`https://security.microsoft.com`). In the left menu, under **Investigation & response (1)**, expand **Hunting** if it is collapsed, and then select **Advanced hunting (2)**.

   ![Defender portal navigation with Investigation and response and Advanced hunting highlighted](./media/lab2-t1s1a.png)

1. Paste the following query in a new query tab, and then select **Run query (1)**:

   ```
   AzureActivity
   | where TimeGenerated > ago(24h)
   | summarize Events = count()
   ```

1. Confirm that the **Events** value **(2)** is greater than 0. If it is 0, wait 5 minutes and run the query again. If it is still 0, contact CloudLabs support at cloudlabs-support@spektrasystems.com before you continue: activity that happens before the data flows never reaches the workspace, so the attack would go undetected.

   ![Advanced hunting with the AzureActivity query, the Run query button and the Events count](./media/lab2-t1s1.png)

1. Open a new tab and go to `https://portal.azure.com`. If you are asked to sign in, sign in the same way as in Lab 1, Task 1, with the following credentials:

   - **Email:** <inject key="AzureAdUserEmail" enableCopy="true"/>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword" enableCopy="true"/>

1. In the search box at the top of the portal, type `Resource groups`, and then under **Services**, select **Resource groups (1)**.

   ![Azure portal search results with Resource groups highlighted under Services](./media/lab2-t1s4a.png)

1. On the **Resource groups** page, select **+ Create (1)**.

   ![Resource groups page with the Create button highlighted](./media/lab2-t1s4b.png)

1. On the **Basics** tab, keep the Azure subscription for this lab, and enter the following values:

   - **Resource group name (1):** `fab-depot-rg-<inject key="DeploymentID" enableCopy="false"/>`
   - **Region (2):** **(US) East US**

   ![Create a resource group Basics tab with the fab-depot-rg resource group name and the East US region](./media/lab2-t1s6a.png)

1. Select **Review + create (1)** at the bottom of the page.

   ![Review + create button at the bottom of the Create a resource group page](./media/lab2-t1s6b.png)

1. On the **Review + create (1)** tab, check the values **(2)**, and then select **Create (3)**. The resource group is created in a few seconds.

   ![Create a resource group Review + create tab with the subscription, the fab-depot-rg resource group name, East US and the Create button](./media/lab2-t1s6.png)

1. In the search box at the top of the portal, type `Network security groups`, and then under **Services**, select **Network security group (1)**.

   ![Azure portal search results with Network security group highlighted under Services](./media/lab2-t1s7a.png)

1. On the **Network security groups** page, select **+ Create (1)**.

   ![Network security groups page with the Create button highlighted](./media/lab2-t1s7b.png)

1. On the **Basics** tab of **Create network security group**, keep the Azure subscription for this lab, enter or select the following values, and then select **Review + create (4)**:

   - **Resource group (1):** `fab-depot-rg-<inject key="DeploymentID" enableCopy="false"/>`
   - **Name (2):** `fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/>`
   - **Region (3):** **East US**

   ![Create network security group Basics tab with the fab-depot-rg resource group, the fab-depot-nsg name, East US and the Review + create button](./media/lab2-t1s8.png)

1. When **Validation passed (1)** appears, select **Create (2)**. Wait until the deployment completes.

   ![Create network security group Review + create tab with Validation passed and the Create button](./media/lab2-t1s9.png)

   > **Note:** Keep this Azure portal tab open. You use it in Task 2, and you return to it at the end of Task 4 to launch the attack.

## Task 2: Configure the Microsoft Graph Integration Profile

In this task, you will give generated playbooks a secure connection to Microsoft Graph, so that a playbook can write comments on Fabrikam's alerts. You register an app in Microsoft Entra ID, grant it permission to update security alerts, and save its credentials in an integration profile in the Defender portal.

1. In the Azure portal tab, in the search box at the top of the portal, type `Microsoft Entra ID`, and then under **Services**, select **Microsoft Entra ID (1)**.

   ![Azure portal search results with Microsoft Entra ID highlighted under Services](./media/lab2-t2s1a.png)

1. In the left menu, under **Manage (1)**, select **App registrations (2)**.

   ![Microsoft Entra ID left menu with Manage and App registrations highlighted](./media/lab2-t2s1b.png)

1. Select **+ New registration (1)**.

   ![App registrations toolbar with the New registration button highlighted](./media/lab2-t2s2a.png)

1. In **Name (1)**, enter `FAB-Graph-Integration`. Leave the other values unchanged.

   ![Register an application page with FAB-Graph-Integration entered in the Name box](./media/lab2-t2s2b.png)

1. At the bottom of the page, select **Register (1)**. The app **Overview** page opens.

   ![Register button at the bottom of the Register an application page](./media/lab2-t2s2c.png)

1. On the **Overview** page, open Notepad on the lab VM and copy the **Application (client) ID (1)** into it. You use it later in this task.

   ![Essentials section of the app Overview page with the Application (client) ID highlighted](./media/lab2-t2s3b.png)

1. In the left menu, under **Manage (1)**, select **Certificates & secrets (2)**.

   ![App left menu with Manage and Certificates and secrets highlighted](./media/lab2-t2s4a.png)

1. On the **Client secrets** tab, select **+ New client secret (1)**.

   ![Certificates and secrets page with the New client secret button highlighted](./media/lab2-t2s4b.png)

1. In **Description (1)**, enter `FAB playbooks`, keep the default **Expires** value, and then select **Add (2)**.

   ![Add a client secret pane with FAB playbooks entered in the Description box and the Add button](./media/lab2-t2s4c.png)

1. In the row of the new secret, select **Copy to clipboard** next to the **Value** (not the **Secret ID**), and paste the value into Notepad right away. You cannot read it again after you leave the page.

   ![Client secrets list with the Copy to clipboard icon next to the new secret's Value highlighted](./media/lab2-t2s5.png)

   > **Important:** Do not save the Notepad file or capture the secret in a screenshot, and clear it from Notepad at the end of this task. In production, Contoso MSS would use a short expiry, keep the secret in an approved vault and rotate it.

1. In the left menu, under **Manage (1)**, select **API permissions (2)**.

   ![App left menu with Manage and API permissions highlighted](./media/lab2-t2s6a.png)

1. Select **+ Add a permission (1)**.

   ![API permissions page with the Add a permission button highlighted](./media/lab2-t2s6b.png)

1. In the **Request API permissions** pane, select **Microsoft Graph (1)**.

   ![Request API permissions pane with the Microsoft Graph card highlighted](./media/lab2-t2s6c.png)

1. Select **Application permissions (1)**.

   ![Microsoft Graph permission types with Application permissions highlighted](./media/lab2-t2s6d.png)

1. In the **Select permissions** search box, type `SecurityAlert`. Expand **SecurityAlert** if it is collapsed, and then select the **SecurityAlert.ReadWrite.All (1)** check box. The playbook writes a comment on the alert, so the read-only **SecurityAlert.Read.All** is not enough.

   ![Select permissions list filtered to SecurityAlert with the SecurityAlert.ReadWrite.All check box selected](./media/lab2-t2s7a.png)

1. Select **Add permissions (1)**.

   ![Add permissions button at the bottom of the Request API permissions pane](./media/lab2-t2s7b.png)

1. Select **Grant admin consent for** *your tenant name* **(1)**, and then select **Yes**.

   ![API permissions toolbar with the Grant admin consent button highlighted](./media/lab2-t2s9a.png)

   ![Grant admin consent confirmation with the Yes button highlighted](./media/lab2-t2s9b.png)

   > **Note:** Admin consent needs the Global Administrator or Privileged Role Administrator role. If the button is unavailable, contact CloudLabs support at cloudlabs-support@spektrasystems.com. Without consent, the playbook cannot write the comment on the alert in Task 5.

1. Confirm that **SecurityAlert.ReadWrite.All (1)** is listed under **Microsoft Graph** with the type **Application** and the status **Granted for** your tenant.

   ![Configured permissions list with SecurityAlert.ReadWrite.All granted for the tenant](./media/lab2-t2s9.png)

1. Switch to the Defender portal tab (`https://security.microsoft.com`). In the left menu, select **Microsoft Sentinel (1)** > **Configuration (2)** > **Automation (3)**.

   ![Defender portal left menu with Microsoft Sentinel, Configuration and Automation highlighted](./media/lab2-t2s10a.png)

1. Select the **Integration profiles (1)** tab.

   ![Automation page with the Integration profiles tab highlighted](./media/lab2-t2s11a.png)

1. Above the list, select **+ Create (1)**.

   ![Integration profiles list toolbar with the Create button highlighted](./media/lab2-t2s11.png)

1. Keep **Predefined provider integrations** selected, select the **Microsoft Graph (1)** provider, and select **Next**.

   ![Select a provider page with Predefined provider integrations selected and the Microsoft Graph provider highlighted](./media/lab2-t2s12.png)

1. On the **Name and authentication** page, enter the following values:

   | Field | Value |
   | --- | --- |
   | **Integration name (1)** | `FAB-Graph-Profile` |
   | **Description (2)** | `Contoso MSS access to Microsoft Graph for Fabrikam playbooks` |
   | **Client ID (3)** | The Application (client) ID you copied |
   | **Client secret (4)** | The client secret Value you copied |

   ![Provide name and authentication details page with the integration name, description, Client ID and Client secret filled in](./media/lab2-t2s13.png)

1. Select **Next** to open the **Summary** page, check the values, and then select **Create**.

1. Confirm that **FAB-Graph-Profile (1)** appears in the **Integration profiles** list.

   ![Integration profiles list with FAB-Graph-Profile highlighted](./media/lab2-t2s14.png)

   > **Note:** You can change the name and description of a profile later, but not its authentication method.

1. Clear the client secret from Notepad.

1. If you skipped connecting **Azure Activity** to UEBA in Lab 1, Task 9, connect it now with Lab 1, Task 9, Step 11, and then validate Lab 1, Task 9 again.

## Task 3: Generate the Playbook from Natural Language

In this task, you will describe the enrichment that Contoso MSS analysts do by hand today, and let the Playbook Generator turn it into a Python playbook named `FAB-Alert-Enrichment`, with tests.

1. On the **Automation** page in the Defender portal (**Microsoft Sentinel** > **Configuration** > **Automation**), select the **Playbooks (1)** tab. If the **Introducing native, AI-powered automation** dialog opens, select **Close**.

   ![Automation page with the Playbooks tab highlighted](./media/lab2-t3s1.png)

1. Select **+ Create (1)** > **Generated playbook (2)**.

   ![Playbooks list toolbar with the Create menu open and Generated playbook highlighted](./media/lab2-t3s2.png)

1. In **Playbook name (1)**, enter `FAB-Alert-Enrichment`. Under **Input type**, keep **Alert (2)** selected, and select **Continue (3)**. An embedded Visual Studio Code environment opens with the Playbook Generator. Wait about 30 seconds for the editor to load, and close any notification that appears.

   ![Create a new Generated playbook pane with FAB-Alert-Enrichment as the playbook name, Alert selected as the input type and the Continue button](./media/lab2-t3s3.png)

1. The session starts in **Plan** mode. In the chat box **(1)** at the bottom of the **Cline** pane, enter the following description and press **Enter**:

   ```
   Create a playbook that runs when an alert is created. Read the alert and its entities. Add a comment to the same alert that starts with "Contoso MSS enrichment" and then lists the alert's account entities and IP address entities. Use the Microsoft Graph integration profile FAB-Graph-Profile.
   ```

   ![Cline chat box with the playbook description entered and Plan mode selected below it](./media/lab2-t3s4.png)

1. If the generator asks to fetch documentation URLs or asks a clarifying question, approve the request or answer the question in the chat.

   > **Note:** If the generator reports a missing integration profile, select **Add integration profile** at the top of the editor and select **FAB-Graph-Profile**.

1. Review the plan and the flow diagram. Check that the plan reads the alert, collects the account and IP entities, and posts one comment to the alert. If anything is different, describe the change in the chat.

1. When the plan is right, select **Act** at the bottom of the chat pane to switch to **Act** mode. Wait for the generator to produce the Python code and the documentation.

   ![Cline pane asking to review the plan, with the Act switch highlighted at the bottom](./media/lab2-t3s7.png)

1. When the generator asks to edit a file (**Playbook.py**, **Documentation.md** or **PlaybookTests.json**), select **Save**. This happens more than once.

   ![Cline pane asking to edit Playbook.py, with the Save button highlighted](./media/lab2-t3s8.png)

1. When the generator asks you to review the playbook, select **Approve**. It checks the integration and then asks for an alert ID for an execution test.

   ![Cline pane asking to review the playbook, with the Approve option highlighted](./media/lab2-t3s9.png)

1. When the generator asks for an alert ID, type `skip` in the chat box and press **Enter**.

   ![Cline pane asking for the alert ID, with the chat box highlighted](./media/lab2-t3s10.png)

   > **Note:** With `skip`, the generator ends without a live test. The playbook first runs for real when the alert from the Task 4 attack arrives, and you check its `Contoso MSS enrichment` comment in Task 5.

1. Wait for the generator to finish. It reports **Task Completed (1)** and summarizes the test result.

   ![Playbook Generator chat showing Task Completed with the list of generated files](./media/lab2-t3s11.png)

   > **Note:** If the integration check in Step 9 reports an authorization error, the Microsoft Graph permission from Task 2 is still taking effect, which can take up to two hours. Continue with the next step to save the playbook. The automation rule still runs it once the permission is active.

1. Review the generated code in the **Playbook.py** tab and the documentation in the **Documentation.md** tab.

1. At the top right of the editor, select **Save** > **Save and close (1)**. The playbook is created in an inactive state; you activate it in Task 4.

   ![Playbook editor Save menu with Save and close highlighted](./media/lab2-t3s13.png)

   > **Note:** Selecting **Save** in the chat saves only the current step. Use **Save** > **Save and close** at the top right of the editor to save the playbook. Generating and testing usually takes about 15 minutes.

## Task 4: Create an Automation Rule and Launch the Attack

In this task, you will create an enhanced automation rule that runs `FAB-Alert-Enrichment` on every new alert from the depot NSG detection, so that no analyst has to start the enrichment. With the automation in place, you switch back to the attacker and add an inbound rule that allows Remote Desktop (RDP) from anywhere.

1. On the **Automation** page, select the **Automation rules (1)** tab, and then select **Create (2)**, the plus sign at the start of the toolbar above the list (not the **Create** menu at the top right).

   ![Automation rules tab with the Create button above the list highlighted](./media/lab2-t4s1.png)

1. In **Name (1)**, enter `FAB - Enrich depot NSG alerts`. The rule type is **Enhanced rule**.

1. In **Trigger (2)**, select **When alert is created**.

   ![Create automation rule pane with the FAB - Enrich depot NSG alerts name and the When alert is created trigger](./media/lab2-t4s3.png)

1. Keep **Workspaces** set to **All** and **Sentinel Scope** set to **All available and future Sentinel scopes**.

1. Under **Conditions**, select **+ Add (1)**.

   ![Conditions section of the Create automation rule pane with the Add button highlighted](./media/lab2-t4s5a.png)

1. Set the condition **(1)**: **Property** to **Analytic Rule Name**, **Operator** to **Equals**, and in **Value** select **FAB - Inbound rule added to depot NSG**. Select an empty part of the pane to close the list.

   ![Condition with Analytic Rule Name, Equals and FAB - Inbound rule added to depot NSG](./media/lab2-t4s5.png)

   > **Note:** If **FAB - Inbound rule added to depot NSG** is not in the **Value** list, check that the analytics rule from Lab 1, Task 8 is saved and enabled.

1. Under **Action**, keep **Run generated playbook** selected and select **FAB-Alert-Enrichment (1)** in the playbook list. The playbook shows an **Inactive** badge. Select **Activate playbook (2)** below it.

   ![Action section with the FAB-Alert-Enrichment playbook showing the Inactive badge, and Activate playbook highlighted](./media/lab2-t4s6.png)

1. In the **Review generated playbook** dialog, select **Activate anyway**. You already reviewed the plan, the code and the mock test results in Task 3.

   ![Review generated playbook dialog with the Activate anyway button highlighted](./media/lab2-t4s7.png)

1. Keep **Status (1)** set to **Active**, and select **Create (2)**.

   ![Create automation rule pane with the condition, the FAB-Alert-Enrichment action, Status set to Active and the Create button highlighted](./media/lab2-t4s8.png)

1. Confirm that **FAB - Enrich depot NSG alerts (1)** appears on the **Automation rules** tab with the status **Active**, the trigger **When alert is created** and the action **Run generated playbook: FAB-Alert-Enrichment**.

   ![Automation rules tab listing FAB - Enrich depot NSG alerts with status Active, trigger When alert is created and action Run generated playbook](./media/lab2-t4s9.png)

   > **Note:** If the list shows 0 items, reload the page.

1. Now launch the attack. Switch to the Azure portal tab. In the search box at the top of the portal, type `Network security groups`, and then under **Services**, select **Network security group (1)**.

   ![Azure portal search results with Network security group highlighted under Services](./media/lab2-t4s10s.png)

1. Select **fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/> (1)**.

   ![Network security groups list with the fab-depot-nsg network security group highlighted](./media/lab2-t4s10a.png)

1. In the left menu, under **Settings**, select **Inbound security rules (1)**.

   ![Network security group left menu with Inbound security rules highlighted](./media/lab2-t4s10b.png)

1. Select **+ Add (1)**. The **Add inbound security rule** pane opens.

   ![Inbound security rules toolbar with the Add button highlighted](./media/lab2-t4s10c.png)

1. Enter the following values. Leave every other value unchanged.

   | Setting | Value |
   | --- | --- |
   | **Source** | **Any** |
   | **Source port ranges** | `*` |
   | **Destination** | **Any** |
   | **Service (1)** | **RDP** (this fills in **Destination port ranges** `3389` and **Protocol** **TCP**) |
   | **Action** | **Allow** |
   | **Priority** | `100` |
   | **Name (2)** | `Allow-RDP-Any` |

   > **Note:** **Priority** is `100` by default. If the pane warns that RDP port 3389 is exposed to the internet, that is expected: an attacker would ignore it, and in this lab the NSG is attached to nothing.

1. Select **Add (3)**.

   ![Add inbound security rule pane with RDP selected as the service, Allow-RDP-Any as the name and the Add button](./media/lab2-t4s11.png)

1. When **Allow-RDP-Any** appears in the list, confirm that it has the priority **100**, the port **3389** and the protocol **TCP**. A warning icon appears next to the name. Write down the time. This change starts the clock: Azure Activity delivers the event to the workspace, and the 5-minute analytics rule raises an alert in about 10 to 20 minutes. You check how fast the automation responded in Task 5.

   ![Inbound security rules list with Allow-RDP-Any at priority 100, port 3389 and TCP above the default rules](./media/lab2-t4s12.png)

   > **Note:** If the portal blocks the rule with an Azure Policy error, contact CloudLabs support at cloudlabs-support@spektrasystems.com. Keep this Azure portal tab open; you use it again in Task 5.

## Task 5: Verify the Response and Contain the Attack

In this task, you will find the alert that your simulated attack raised, confirm that the automation enriched it without you, and then contain the attack by removing the rule the attacker added.

1. In the Defender portal, select **Cases (1)**, and then select the **Incident (2)** tab. If the list shows **No incident cases found**, remove the **Priority score** filter, because lab cases have a low priority score.

   ![Defender portal left menu with Cases highlighted and the Incident tab of the Cases page](./media/lab2-t5s1.png)

1. Select **Refresh (1)** until the `FAB - Inbound rule added to depot NSG` incident case appears. Write down its **Case ID** from the **Case ID** column, and then select its name **(2)** to open it. You work this case in Task 7.

   ![Incident cases list with the Refresh button and the FAB - Inbound rule added to depot NSG case highlighted](./media/lab2-t5s2.png)

   > **Note:** The alert usually arrives 10 to 20 minutes after you add the rule in Task 4. If there is no case yet, do Task 6 and then come back. If there is no case 25 minutes after the change, run `AzureActivity | where OperationNameValue has "SECURITYRULES/WRITE"` in **Investigation & response** > **Advanced hunting**. If the query returns your change, the alert is on its way: continue with Task 6 and come back to this task before Task 7. If the query returns nothing but the Azure Activity connector from Lab 1, Task 7 now shows a time in **Last data received**, the change was made before data arrived: delete `Allow-RDP-Any` with Steps 8 to 11 of this task, add it again with Task 4, Steps 11 to 17, and then continue with Task 6 and return to Step 2 of this task when the case appears. If **Last data received** shows no time, contact CloudLabs support at cloudlabs-support@spektrasystems.com.

1. If a **Filter your timeline** tip appears, close it with **X**. In the case menu, select **Artifacts** > **Activities (1)**. Confirm that a row **Run Playbook (2)** with the type **Playbook run** is listed. This row is the automation rule from Task 4 running `FAB-Alert-Enrichment` on the new alert.

   ![Artifacts Activities of the FAB incident case with the Run Playbook row of type Playbook run highlighted](./media/lab2-t5s3.png)

   > **Note:** If the case has no **Run Playbook** row, the automation rule did not run. Check that `FAB - Enrich depot NSG alerts` shows the status **Active** on the **Automation rules** tab, and contact CloudLabs support at cloudlabs-support@spektrasystems.com. If the **Run Playbook** row shows a failure and the alert has no comment, the Microsoft Graph permission from Task 2 is not active yet. Continue, and check the alert again at the end of Task 9.

1. In the case menu, select **Artifacts** > **Alerts (1)**, and then select the alert name **(2)** to open it.

   ![Case menu with Alerts selected under Artifacts and the FAB - Inbound rule added to depot NSG alert in the list](./media/lab2-t5s4.png)

1. In the right pane, under **Impacted assets**, check **Users**: your lab account, and **Cloud Resources**: **allow-rdp-any**. The **Related events** table shows your IP address in **CallerIpAddress**.

1. On the alert page, scroll the right pane down to **Comments & history**. Find the **API Action** comment **(1)** that starts with `Contoso MSS enrichment` and lists the account and the IP address.

   ![Comments and history of the FAB alert with the Contoso MSS enrichment comment listing the account and IP address entities](./media/lab2-t5s5.png)

   > **Note:** The comment text can vary because the playbook code was generated by AI. If the comment is not there yet, refresh the alert page after a minute.

1. Compare the times in **Comments & history** with the time you wrote down in Task 4, Step 17. The alert arrived about 10 to 20 minutes after your change, and the comment was added a few seconds after **Alert linked to incident**, with no analyst involved.

1. Contain the attack. In the Azure portal tab, open the **Network security groups** list as in Task 4, Step 11, and select **fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/> (1)**.

   ![Network security groups list with the fab-depot-nsg network security group highlighted](./media/lab2-t5s7a.png)

1. In the left menu, under **Settings**, select **Inbound security rules (1)**.

   ![Network security group left menu with Inbound security rules highlighted](./media/lab2-t5s7b.png)

1. Select the check box of **Allow-RDP-Any (1)**, and then select **Delete (2)**.

   ![Inbound security rules list with Allow-RDP-Any selected and the Delete button highlighted](./media/lab2-t5s8.png)

1. In the **Delete security rule** dialog, select **Yes**. Confirm that only the default rules remain. The portal records the deletion as a change to the network security group (`NETWORKSECURITYGROUPS/WRITE`), not as a new security rule, so it does not raise a second alert.

   ![Delete security rule dialog with the Yes button highlighted](./media/lab2-t5s8y.png)

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="c7fe7bd7-ad01-4471-b09f-fb5f9b65aa0f" />

## Task 6: Configure the Case Template for Fabrikam

In this task, you will set up the generic case template so that every Fabrikam request carries Fabrikam's customer ID, can be marked as waiting on Fabrikam, and is measured against the 4-hour SLA.

1. In the Defender portal, go to **Cases**, and then select **Case management settings (1)** at the top right. In a narrower window, it is under **More options** (**...**).

   ![Cases page with Case management settings highlighted at the top right](./media/lab2-t6s1.png)

   > **Note:** Do not select **Switch back to incidents**. It asks to switch the whole organization back to incidents.

1. Select the **Generic (1)** tab. The **Custom fields** page of the generic case template opens. Select **Create (2)**.

   ![Case management settings with the Generic tab and the Create button highlighted, and the Custom fields, Custom statuses, and SLA Management menu](./media/L04-E1-T3-01-case-management-settings.png)

1. In **Field name (1)**, enter `Customer ID`. In **Field type (2)**, leave **Text Field** selected.

   ![Create Custom Field pane with Customer ID as the field name and Text Field as the field type](./media/L04-E1-T3-02-create-custom-field-pane.png)

1. At the bottom of the pane, select **Save (1)**.

   ![Save and Cancel buttons at the bottom of the Create Custom Field pane with Save highlighted](./media/lab2-t6s3b.png)

1. Confirm that **Customer ID (1)** appears in the list with the type **String**.

   ![Custom fields list showing Customer ID with the type String](./media/L04-E1-T3-02b-custom-field-listed.png)

1. In the left menu, select **Custom statuses (1)**. Under the **In Progress** category, select **Add (2)**. Enter `Awaiting customer` in the new status box **(3)**, and then select the check mark at the end of the box.

   ![Custom statuses page with Add under In Progress and Awaiting customer entered in the new status box](./media/lab2-t6s5a.png)

   > **Note:** Custom statuses are grouped under the **New**, **In Progress**, and **Closed** categories. The built-in **Open** status belongs to **In Progress**.

1. Confirm that **Awaiting customer (1)** is listed under **In Progress**, and then select **Save (2)**. Confirm that **Custom statuses updated successfully** appears.

   ![Awaiting customer listed under In Progress and the Save button highlighted](./media/lab2-t6s5.png)

1. In the left menu, select **SLA Management (1)**, and then select **Create (2)**. The **Create SLA policy** wizard opens.

   ![SLA Management page of the generic case template with the SLA Management menu item and the Create button highlighted](./media/L04-E1-T3-03-sla-management-list.png)

1. On the **Policy name** step, enter `FAB - High severity 4 hours` in **Policy name (1)** and `Time from New to Closed for Fabrikam requests` in **Description (2)**, and then select **Next (3)**. The policy measures every generic case, whatever its priority. The name follows Fabrikam's 4-hour SLA.

   ![Create SLA policy, Policy name step with FAB - High severity 4 hours, its description, and the Next button](./media/lab2-t6s7.png)

1. On the **Start & end criteria** step, under **Start criteria**, set the condition **(1)** to **Status**, **Equals**, and **New**: select **Select a filter** > **Status**, select **Equals** as the operator and **New** as the value, and then select **Apply**.

   ![Start criteria with the condition Status Equals New](./media/L04-E1-T3-05-sla-wizard-start-criteria.png)

1. Scroll down to **End criteria** and set its condition **(1)** to **Status**, **Equals**, and **Closed** in the same way. Then select **Next (2)**. **Next** stays unavailable until both criteria are set.

   ![End criteria with the condition Status Equals Closed and the Next button available](./media/L04-E1-T3-05b-sla-wizard-end-criteria.png)

1. On the **Pause criteria (optional)** step, leave the defaults and select **Next (1)**. The clock keeps running while Contoso MSS waits on Fabrikam.

   ![Pause criteria step with no conditions and the Next button highlighted](./media/L04-E1-T3-06-sla-wizard-pause-criteria.png)

1. On the **Timers** step, keep **Apply the same time limit to all cases (1)** selected. In **Exceeded SLA after (minutes) (2)**, enter `240` (4 hours), and select **Next (3)**.

   ![Timers step with Apply the same time limit to all cases selected, 240 in Exceeded SLA after (minutes), and the Next button](./media/lab2-t6s11.png)

1. On the **Recalculate** step, keep **Don't recalculate (1)** and select **Next (2)**.

   ![Recalculate step with Don't recalculate selected and the Next button highlighted](./media/L04-E1-T3-08-sla-wizard-recalculate.png)

1. On the **Review & create** step, check the summary **(1)**: the policy name, **Status is New**, **Status is Closed**, **No conditions defined**, **exceeded after 240 minutes**, and **Don't recalculate**. Then select **Create (2)**.

   ![Review & create step for FAB - High severity 4 hours with the summary and the Create button](./media/lab2-t6s13.png)

1. When **Policy created successfully** appears, select **Done**. On the **SLA Management (1)** page, confirm that **FAB - High severity 4 hours (2)** is listed.

   ![SLA Management page listing FAB - High severity 4 hours](./media/lab2-t6s14.png)

## Task 7: Work the Depot NSG Incident Case

In this task, you will take ownership of the depot NSG incident case from Task 5, record the containment for Fabrikam, and close the case with a classification and closing notes, the way a Contoso MSS analyst hands over a finished case.

1. On the **Cases** page, select the **Incident (1)** tab, and then select the name **(2)** of the `FAB - Inbound rule added to depot NSG` incident case with the **Case ID** you wrote down in Task 5. Select the name itself: selecting elsewhere in the row opens a side pane instead of the case page. If a tour named **Overview** opens, close it with **X**. If the **Copilot** pane opens on the right, close it.

   ![Incident tab of the Cases page with the FAB incident case name highlighted](./media/lab2-t7s0.png)

1. Check the case header **(1)**: the status is **New**, the severity is **High**, the case is unassigned, and the classification is **Not set**. At the top right of the case, select **Manage case** (the pencil icon) **(2)**.

   ![Incident case header with status New, severity High, Unassigned and Not set, and the Manage case pencil icon highlighted](./media/lab2-t7s1.png)

1. Select the **Assigned to (1)** box, and then select **Me (2)** from the **Suggested** list.

   ![Manage case pane with the Assigned to box and Me in the Suggested list highlighted](./media/lab2-t7s3a.png)

1. At the bottom of the **Manage case** pane, select **Save (1)**. The header now shows your name as the assignee.

   ![Save and Cancel buttons at the bottom of the Manage case pane with Save highlighted](./media/lab2-t7s3b.png)

1. Under the case name, open the **Status** list **(1)** and select **Open (2)** under **In Progress**. The change saves as soon as you select it.

   ![Status list of the incident case open with Open under In Progress highlighted](./media/lab2-t7s4.png)

   > **Note:** The **Awaiting customer** status from Task 6 belongs to the generic case template, so it does not appear in this incident case.

1. In the left pane, under **Artifacts**, select **Alerts (1)**, and then select the alert name **(2)**. The alert page opens.

   ![Alerts list of the case with Alerts in the left pane and the FAB alert name highlighted](./media/lab2-t7s5a.png)

1. In the right pane of the alert page, scroll down to **Comments & history** and read the **API Action** comment `Contoso MSS enrichment` **(1)** from Task 5. This is the context the playbook prepared for you.

   ![API Action comment Contoso MSS enrichment on the alert, with the entities blurred](./media/lab2-t7s5b.png)

1. At the top of the alert page, select **View case page (1)** to return to the case.

   ![Part of case banner at the top of the alert page with View case page highlighted](./media/lab2-t7s5c.png)

1. In the left pane, select **Comments & Attachments (1)**.

   ![Case menu with Comments & Attachments highlighted](./media/lab2-t7s9a.png)

1. On the **Comments** tab, enter the following comment in the comment box at the bottom **(1)**, and then select **Send** (the arrow icon) **(2)**:

   `Contoso MSS removed Allow-RDP-Any from fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/>. The NSG is attached to no network. Fabrikam asked to confirm whether the change was authorized.`

   ![Comment box with the containment comment entered and the Send arrow highlighted](./media/lab2-t7s6a.png)

1. Confirm that your comment **(1)** appears on the **Comments** tab.

   ![Comments tab of the incident case with the containment comment posted](./media/lab2-t7s6.png)

1. Open the classification list next to the assignee (it shows **Not set**) **(1)**, point to **True Positive (2)**, and select **Malicious User Activity (3)**. A real attacker with stolen credentials made this change, so it is a true positive.

   ![Classification list with True Positive expanded and Malicious User Activity highlighted](./media/lab2-t7s7.png)

   > **Note:** Determination names can vary by tenant. If **Malicious User Activity** is not offered, select **Other** under **True Positive**.

1. Open the **Status** list **(1)** and select **Closed (2)**. The **Closing notes** dialog opens.

   ![Status list of the incident case with Closed highlighted](./media/lab2-t7s8a.png)

1. In the **Closing notes** dialog, enter the following text in **Closing notes (1)**, and then select **Save (2)**:

   ```
   True positive. Inbound RDP rule added to the depot NSG with an administrator account. Alert enriched automatically by FAB-Alert-Enrichment. Rule removed by Contoso MSS. Follow-up with Fabrikam tracked in a generic case.
   ```

   ![Closing notes dialog with the FAB closing notes and the Save button](./media/lab2-t7s8.png)

   > **Note:** If the text does not fit in the box, drag the resize handle at the bottom right of the box to make it taller.

1. Confirm that the case header shows the status **Closed (1)** and the classification **True Positive (2)**. Closing the case also resolves its alert. You use this closed case again in Lab 6, Task 3.

   ![Incident case header with the status Closed and the classification True Positive highlighted](./media/lab2-t7s9.png)

## Task 8: Open a Generic Case for Fabrikam's Request

In this task, you will log the follow-up request from Fabrikam's IT manager, who wants Contoso MSS to confirm whether the firewall change was authorized. You track it as a generic case, link it to the incident case, and watch the 4-hour SLA timer from Task 6 count down.

1. Select **Cases (1)**, select the **Generic (2)** tab, and then select **Create (3)**.

   ![Cases page with the Cases menu item, the Generic tab, and the Create button highlighted](./media/L04-E1-T2-01-generic-tab.png)

   > **Note:** If a **Welcome to Cases** pop-up appears when you open the **Generic** tab, select **Got it** before you select **Create**.

1. In the **Create case** pane, enter `FAB - Customer request: confirm the firewall change` in **Case name (1)**. In **Status** and **Priority (2)**, keep **New** and select **High**.

   ![Create case pane with the FAB customer request name, status New, and priority High](./media/lab2-t8s2.png)

1. At the bottom of the pane, select **Save (1)**.

   ![Create case pane with the case name, status New and priority High, and the Save button highlighted at the bottom](./media/lab2-t8s2b.png)

1. The SLA column fills in after about a minute. Select **Refresh (1)** until the new case shows the time left in the **SLA: FAB - High severity 4 hours** column **(2)**, for example `3 hr 59 min left`. In a narrower window, scroll to the right to see the column.

   ![Generic cases list with the Refresh button and about 3 hr 59 min left in the SLA column highlighted](./media/lab2-t8s3.png)

1. Select the check box **(1)** of the new case.

   ![Generic cases list with the check box of the new case selected](./media/lab2-t8s4a.png)

1. In the toolbar, select **Manage case (1)**. In a narrower window, **Manage case** is under **More actions** (the three dots).

   ![Generic cases toolbar with Manage case highlighted](./media/L04-E1-T2-02c-generic-manage-case-menu.png)

1. In **Manage case**, set **Status** to **Awaiting customer (1)**. Select the **Assigned to** box and select **Me** from the **Suggested** list **(2)**. In **Customer ID (3)**, enter `FAB-001`.

   ![Manage case pane of the generic case with status Awaiting customer, the assignee, and Customer ID FAB-001](./media/lab2-t8s5.png)

1. At the bottom of the pane, select **Save (1)**.

   ![Save and Cancel buttons at the bottom of the Manage case pane with Save highlighted](./media/lab2-t8s5b.png)

1. Select **Refresh (1)**, and then select the name of the case **(2)**.

   ![Generic cases list with the Refresh button and the FAB customer request case name highlighted](./media/lab2-t8s9.png)

1. In the pane that opens, confirm that the status is **Awaiting customer (1)**, the **Customer ID** is `FAB-001` **(2)**, and the SLA still counts down **(3)**. Waiting on Fabrikam does not stop the clock, because the policy has no pause criteria.

   ![Case pane with the status Awaiting customer, Customer ID FAB-001, and the SLA time remaining highlighted](./media/lab2-t8s6.png)

1. At the bottom of the pane, select **Open case (1)**. If a tour named **Overview** opens, close it with **X**. If the **Case tasks** pane opens on the right, close it.

   ![Open case and Manage case buttons at the bottom of the case pane with Open case highlighted](./media/lab2-t8s6b.png)

1. Select the **Linked objects (1)** tab. With **Incidents** selected on the left, select **Link incidents (2)**.

   ![Linked objects tab of the generic case with the Linked objects tab and Link incidents highlighted](./media/lab2-t8s7a.png)

1. In **Choose incidents to link to case**, if the **Status: New, In progress** filter **(1)** is shown, remove it by selecting its **X**. The incident case you closed in Task 7 is hidden while this filter is on.

   ![Filters of the Choose incidents to link to case pane with the Status New, In progress filter highlighted](./media/lab2-t8s7b.png)

1. Select the check box **(1)** of the `FAB - Inbound rule added to depot NSG` incident, and then select **Link (2)**. The pane closes.

   ![FAB incident selected in the Choose incidents to link to case pane with the Link button highlighted](./media/lab2-t8s7c.png)

1. Confirm that **Incidents (1)** shows **1** and that the FAB incident **(2)** is listed. Anyone who opens Fabrikam's request now sees the incident behind it.

   ![Linked objects tab of the generic case with the FAB incident case linked](./media/lab2-t8s7.png)

1. Check the boundary of the policy. Select **Cases (1)** > **Incident (2)** and scroll the list to the right. Confirm that the incident list has no **SLA: FAB - High severity 4 hours** column: you created the policy in the generic case template, so it measures generic cases only.

   ![Defender portal left menu with Cases highlighted and the Incident tab of the Cases page](./media/lab2-t8s15.png)

   ![Incident list scrolled to the right, with no SLA column after Service sources](./media/lab2-t8s15b.png)

   > **Note:** Do not close the generic case. In production, the analyst closes it when Fabrikam confirms whether the change was authorized, which stops the SLA timer.

## Task 9: Build and Manage the Fabrikam Weekly Security Report Workbook

In this task, you will build the weekly report that shows Fabrikam what happened on the depot network, and save a customer copy the way Contoso MSS would before a customer meeting.

1. In the Defender portal, select **Microsoft Sentinel (1)** > **Threat management (2)** > **Workbooks (3)**.

   ![Defender portal left menu with Microsoft Sentinel, Threat management and Workbooks highlighted](./media/lab2-t9s1.png)

1. On the **My workbooks** tab, select **+ Add (1)** > **Add workbook (2)**.

   ![Workbooks page with the Add menu open and Add workbook highlighted](./media/lab2-t9s2.png)

1. When the new workbook opens, select **Edit (1)** in the toolbar.

   ![New workbook toolbar with the Edit button highlighted](./media/lab2-t9s3.png)

1. The new workbook contains a sample query chart. Select the pencil icon **(1)** above the chart to open its query editor.

   ![New workbook in edit mode with the pencil icon above the sample chart highlighted](./media/lab2-t9s4.png)

1. Make sure that **Data source**, **Resource type** and **Resource (1)** show **Logs (Analytics)**, `microsoft.operationalinsights/workspaces` and **Microsoft-Sentinel-Workspace**.

   ![Query editor with the Data source, Resource type and Resource fields highlighted](./media/lab2-t9s5.png)

1. Replace the sample query with the following query, which counts changes to network security groups by hour and operation. In the **Visualization** list, select **Bar Chart (1)**.

   ```
   AzureActivity
   | where OperationNameValue has "NETWORKSECURITYGROUPS"
   | summarize Changes = count() by bin(TimeGenerated, 1h), OperationNameValue
   ```

   ![Visualization list open in the query editor with Bar Chart highlighted](./media/lab2-t9s6.png)

1. Select **Run Query (1)**. Confirm that the chart shows the changes from Tasks 1, 4 and 5: `MICROSOFT.NETWORK/NETWORKSECURITYGROUPS/WRITE` when you created the NSG in Task 1 and deleted the rule in Task 5, and `.../SECURITYRULES/WRITE` when you added the rule in Task 4. You can turn on **Raw data** above the chart to read the full operation names.

   ![Query editor with the NSG changes query, the Run Query button and the bar chart of NSG changes](./media/lab2-t9s7.png)

1. Select **Apply Changes (1)** at the top of the query editor.

   ![Query editor top bar with the Apply Changes button highlighted](./media/lab2-t9s8.png)

1. At the bottom of the workbook, select **+ Add (1)** > **Add data source + visualization (2)**. In the new query step, make sure that **Data source**, **Resource type** and **Resource** show the same values as in Step 5.

   ![Workbook Add menu with Add data source + visualization highlighted](./media/lab2-t9s9a.png)

1. Enter the following query, which counts the workspace's alerts by severity. In the **Visualization** list, select **Pie Chart (1)**, and then select **Run Query (2)**.

   ```
   SecurityAlert | summarize Alerts = count() by AlertSeverity
   ```

   ![Second query step with Pie Chart highlighted in the Visualization list and the Run Query button](./media/lab2-t9s10.png)

1. Confirm that the pie shows at least a **High** slice, and then select **Done Editing (1)** at the bottom of the query step.

   ![Second query step with the alerts by severity pie and the Done Editing button highlighted](./media/lab2-t9s11.png)

1. In the workbook toolbar, select **Done Editing (1)**.

   ![Workbook toolbar with the Done Editing button highlighted](./media/lab2-t9s12.png)

1. Select **Save (1)**.

   ![Workbook toolbar with the Save button highlighted](./media/lab2-t9s13.png)

1. In the **Save Workbook** dialog, enter **Title (1)** `Fabrikam weekly security report`, make sure that **Workspace (2)** is **Microsoft-Sentinel-Workspace** and **Location (3)** is **East US**, and then select **Save (4)**.

   ![Save Workbook dialog with the title Fabrikam weekly security report, Microsoft-Sentinel-Workspace, East US and the Save button](./media/lab2-t9s14.png)

1. When the workbook title appears at the top of the page and **Save** is unavailable, select **Save As (1)** in the toolbar.

   ![Saved workbook toolbar with the Save As button highlighted](./media/lab2-t9s15.png)

1. In **Title (1)**, enter `Fabrikam weekly security report - customer copy`, keep the workspace and location, and then select **Save (2)**. A customer copy lets you adjust the report for a meeting without changing the master report.

   ![Save Workbook dialog with the customer copy title and the Save button](./media/lab2-t9s16.png)

1. In the left menu, select **Workbooks** again. On the **My workbooks** tab, confirm that `Fabrikam weekly security report` **(1)** and `Fabrikam weekly security report - customer copy` **(2)** are listed.

   ![My workbooks tab listing Fabrikam weekly security report and its customer copy](./media/lab2-t9s17.png)

1. For this lab, remove the copy. Select the row of `Fabrikam weekly security report - customer copy` **(1)**.

   ![My workbooks list with the customer copy row highlighted](./media/lab2-t9s18a.png)

1. In the details pane that opens, confirm that the title is `Fabrikam weekly security report - customer copy`, and then select **Delete (1)**.

   ![Delete button at the bottom of the workbook details pane](./media/lab2-t9s18.png)

1. In the **Delete** dialog, select **Yes**.

   ![Delete dialog asking to delete the workbook, with the Yes button highlighted](./media/lab2-t9s18b.png)

1. Confirm that only `Fabrikam weekly security report` **(1)** remains on the **My workbooks** tab.

   ![My workbooks tab with only Fabrikam weekly security report listed](./media/lab2-t9s19.png)

   > **Note:** If the playbook run failed in Task 5, open the depot NSG alert and check for the `Contoso MSS enrichment` comment. If it is still missing, contact CloudLabs support at cloudlabs-support@spektrasystems.com.

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="3a827bb7-5e81-4f49-9cf2-561ff225b947" />

## Review

In this lab, you completed the following:

- Confirmed that Azure activity reaches the workspace, and staged the attack by creating the depot NSG.
- Registered the app `FAB-Graph-Integration` with admin-consented Microsoft Graph permission and saved it as the integration profile `FAB-Graph-Profile`.
- Generated and saved the playbook `FAB-Alert-Enrichment` from a plain-language description.
- Created the enhanced automation rule `FAB - Enrich depot NSG alerts`, which runs the playbook when the depot NSG alert is created, and launched the attack by adding the inbound rule `Allow-RDP-Any`, which triggered the detection from Lab 1.
- Confirmed the automatic enrichment on the alert and its incident case, and contained the attack by deleting the rule.
- Added the custom field `Customer ID`, the custom status `Awaiting customer` and the SLA policy `FAB - High severity 4 hours` to the generic case template.
- Worked the depot NSG incident case from assignment to closure with a comment, a true positive classification and closing notes.
- Opened a generic case for Fabrikam's request, linked it to the incident case, and watched its 4-hour SLA timer count down.
- Built the workbook `Fabrikam weekly security report` with NSG changes and alerts by severity, and saved and removed a customer copy.

You can now tell the Contoso MSS SOC lead that depot NSG alerts are enriched within seconds of being raised with no analyst involved, and that every Fabrikam request carries a visible 4-hour SLA timer and a weekly report that proves it.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![Next button](./media/502.png)

## You have successfully completed the lab
