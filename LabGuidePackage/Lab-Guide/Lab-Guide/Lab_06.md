# Lab 6 - Run agentic security operations with Microsoft Perception

### Estimated Duration: 30 Minutes

## Overview

> **Scenario:** "Can agents work our cases while your team sleeps?" - CISO, Fabrikam Logistics

Contoso MSS takes over Fabrikam's 24x7 monitoring on Monday, and the night shift is where the 9-hour time to acknowledge comes from. In this lab, you set up Microsoft Perception in Fabrikam's tenant, let the Triage Agent give a verdict on a Fabrikam alert, and start an autonomous investigation of the depot NSG incident case from Lab 2. You then check the newest preview capabilities, Codename MDASH and vulnerability shielding, prepare the lab VM for shielding, and clean up the objects you created during the course.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Set up Microsoft Perception
- Task 2: Run the Triage Agent on a Fabrikam alert
- Task 3: Run an agentic playbook from the incident case
- Task 4: Check Codename MDASH in Exposure management
- Task 5: Prepare vulnerability shielding for the lab VM
- Task 6: Clean up the lab objects

## Task 1: Set Up Microsoft Perception

In this task, you will set up Microsoft Perception in Fabrikam's tenant, so that agents can work on Fabrikam's alerts and incident cases. You turn on pay-as-you-go billing on the lab's Azure subscription, connect the security workloads, and set up only the agents that this lab uses.

1. In Microsoft Edge on the lab VM, go to `https://security.microsoft.com`. If you are asked to sign in, enter the email and select **Next**, and then enter the Temporary Access Pass.

   - **Email:** <inject key="AzureAdUserEmail" enableCopy="true"/>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword" enableCopy="true"/>

1. If the menu is collapsed, select **Show navigation**. In the left navigation menu, select **Perception (1)**.

   ![Defender portal navigation menu with Perception highlighted](./media/L08-E1-T2-04-menu-perception.png)

   > **Note:** If the menu has no **Perception** item, the tenant has no Microsoft Defender P2 workload yet. Contact CloudLabs support at cloudlabs-support@spektrasystems.com and continue with Task 4. If the page says **Ask your administrator to set up Perception**, your account does not have the Security Administrator role in this tenant. Contact CloudLabs support at cloudlabs-support@spektrasystems.com. If Perception opens on the **New Chat** page, Perception is already set up: go to the last step of this task and check the agents.

1. On the **Get Perception ready for your team** page, select **Set up Perception**.

   > **[SCREENSHOT PENDING: lab6-t1s3 | Get Perception ready for your team page with the Set up Perception button | source: capture]**

1. In **Step 1: Set up pay as you go**, review the **Pay as you go setup name**, which is filled in for you. Expand **Advanced details** and check that the cloud subscription is the lab subscription. If you can choose the subscription, select the one with this ID:

   - **Subscription ID:** <inject key="SubscriptionID" enableCopy="true"/>

   > **[SCREENSHOT PENDING: lab6-t1s4 | Step 1 Set up pay as you go with the setup name and Advanced details expanded, showing the cloud subscription | source: capture]**

1. Select **Estimate costs**. In the estimator, find the agent outcome for an alert triaged, enter `1100` (Fabrikam's alerts in a month), and enter `0` for the other outcomes. Review the total estimated range, and then close the estimator and return to the setup page.

   > **Note:** The estimator can open in a new browser tab. If it does, close that tab to return to setup. Outcome names can differ slightly in your tenant. The estimate gives Contoso MSS a starting figure for a budget; it does not change anything.

1. Select **Enable pay as you go**. When the confirmation appears, select **Next**.

   > **Note:** Perception is blocked in all its experiences, including chat and sessions, until pay as you go is set up. If you get a permissions error for the subscription, contact CloudLabs support at cloudlabs-support@spektrasystems.com before you continue.

1. In **Step 2: Connect security workloads**, review the **Defender RBAC status** of each workload. Check that **Microsoft Defender for Endpoint** shows **Active**. Agents can work only with data from workloads where Microsoft Defender unified role-based access control (RBAC) is active.

   > **[SCREENSHOT PENDING: lab6-t1s7 | Step 2 Connect security workloads with the Defender RBAC status column and the Manage Defender RBAC button | source: capture]**

1. If **Microsoft Defender for Endpoint** does not show **Active**, select **Manage Defender RBAC**. Turn on the toggle for **Microsoft Defender for Endpoint**, select **Activate** in the confirmation message, and then return to the setup page. Select **Next**.

   > **Note:** Do not activate the **Microsoft Sentinel** workload here. The agents reach the ISOC workspace through the **Allow agents to access Sentinel data** setting in the next step, and the automation you built in Lab 2 keeps its current permissions.

1. In **Step 3: Set up agents**, all agents are selected. Keep these three agents selected and clear every other agent:

   - **Triage Agent** (used in Task 2)
   - **Attack Investigation Agent** (runs the **Investigate attack** playbook in Task 3)
   - **Threat Intelligence Agent** (works with the threat intelligence you reviewed in Lab 4)

   Clearing the other agents saves several minutes of setup. Red team agents, such as the **Recon Agent**, also need more configuration after setup. You can set up any agent later from the **Agents** page.

   > **[SCREENSHOT PENDING: lab6-t1s9 | Step 3 Set up agents with Triage Agent, Attack Investigation Agent and Threat Intelligence Agent selected and the other agents cleared | source: capture]**

1. Under the user and agent permissions, keep these three settings selected:

   - **Dynamically grant run access to qualified users**, so that your account can run the agents with the permissions it already has.
   - **Allow agents to access all device groups**, so that agents can read the lab VM's data.
   - **Allow agents to access Sentinel data**, so that agents can read the depot NSG alert in the ISOC workspace.

1. Select **Set up agents**. The agents are set up one at a time, and each agent shows its status. Wait until all three agents finish.

   > **Note:** If an agent can't be set up, a message names it. Select that agent and select **Set up agents** again. If the device group access step fails, setup could not create the security group it uses for device groups. Contact CloudLabs support at cloudlabs-support@spektrasystems.com, and continue as long as the **Triage Agent** and the **Attack Investigation Agent** are set up.

   > **Important:** Setup creates Microsoft Entra agent identities and agent users in the tenant, and the agents run under them. Do not disable or delete these identities in the Microsoft Entra admin center. If an agent's identity is disabled or blocked, its sessions fail.

1. When setup finishes, select **Start Perception**. The Perception home page opens on **New Chat**.

1. In Perception, select **Agents**. Confirm that the **Triage Agent**, the **Attack Investigation Agent** and the **Threat Intelligence Agent** are listed under **Agents in use**, and that the agents you cleared are listed under **Agents ready for setup**.

   > **[SCREENSHOT PENDING: lab6-t1s13 | Perception Agents page with three agents under Agents in use and the remaining agents under Agents ready for setup | source: capture]**

## Task 2: Run the Triage Agent on a Fabrikam Alert

In this task, you will let the Triage Agent give a verdict on a Fabrikam alert with no analyst involved. This is the work that sits unread overnight today: 62% of Fabrikam's alerts are closed without investigation.

> **Note:** The Triage Agent works only on supported alert types, such as the **Suspicious PowerShell command line** endpoint alert and **Email reported by user as malware or phish**. Alerts from custom analytics rules, such as `FAB - Inbound rule added to depot NSG`, are not on that list, so you investigate that incident case with a different agent in Task 3. In this task, you use the endpoint alert from the detection test you ran in Lab 1, Task 5.

1. In the Defender portal, go to **Investigation & response** > **Advanced hunting**. Run the following query to find the alert IDs of the endpoint alert from Lab 1, Task 5 and the reported email from Lab 4, Task 8:

   ```
   AlertInfo
   | where Timestamp > ago(7d)
   | where ServiceSource == "Microsoft Defender for Endpoint" or Title has "reported by user"
   | project Timestamp, AlertId, Title, ServiceSource
   | order by Timestamp desc
   ```

   **Expected Output:** At least one row with the service source **Microsoft Defender for Endpoint** and a title about a suspicious PowerShell command line, and, if the phishing report from Lab 4, Task 8 raised an alert, a row titled **Email reported by user as malware or phish**.

1. Copy the **AlertId** value of the PowerShell alert from Lab 1, Task 5.

   > **Note:** If there is no PowerShell alert, copy the **AlertId** of the reported email alert instead. The agent doesn't triage resolved alerts, and the Security Alert Triage Agent may have resolved the reported email alert in Lab 4. If you use the reported email alert, or if either alert shows **Resolved**, open it from **Investigation & response** > **Incidents & alerts** > **Alerts**, select **Manage alert**, set **Status** to **In progress**, and select **Save**.

1. Select **Perception** > **Agents**, and then select **Triage Agent** to open its detail page. On the **Overview** tab, review the **Permissions** the agent uses and the **Identity** it runs under. This identity, not your account, appears on the alerts that the agent works on.

   > **[SCREENSHOT PENDING: lab6-t2s3 | Triage Agent detail page, Overview tab, with the Permissions and Identity sections and the New session button | source: capture]**

1. Select **New session**. The agent runs the **Triage alert** playbook, which needs the ID of a supported alert. Paste the alert ID that you copied, and then select **Start session**.

1. Select **Sessions**. The new session shows the status **In progress**. Select the session to open it, and watch the agent's progress in the session chat and in the **Tasks** list on the right.

   > **[SCREENSHOT PENDING: lab6-t2s5 | Triage alert session detail page with the session chat on the left and the Tasks, Inputs and Outputs lists on the right | source: capture]**

1. When the session status is **Completed** (usually a few minutes), select **Overview** in the right pane and read the agent's verdict.

   **Expected Output:** A verdict that classifies the alert as a true positive or a false positive, with step-by-step reasoning. The evidence cites the PowerShell command line that downloads `invoice.exe` from `127.0.0.1` to `C:\test-MDATP-test` on the lab VM. The agent may recognize the pattern as a Microsoft Defender for Endpoint detection test.

   > **Note:** The verdict and wording are AI-generated and may vary. If the session status is **Ended with Failures** and the agent reports that the alert type is not supported, start a new session with the **AlertId** of the reported email alert from step 1.

1. In the session chat, enter the following question and send it:

   ```
   Why did you reach this verdict, and what evidence would change it?
   ```

   **Expected Output:** A short answer that names the evidence behind the verdict, such as the command line, the file path and the device. If the agent does not support follow-up questions for this session, Perception says so.

## Task 3: Run an Agentic Playbook from the Incident Case

In this task, you will start an autonomous tier-2 investigation of the depot NSG incident case from Lab 2, Task 5, which you closed in Lab 2, Task 7. The Fabrikam CISO wants to know whether the attacker did anything else, and the **Investigate attack** playbook answers that with a verdict, a timeline and recommended actions.

1. In the Defender portal, select **Cases (1)**, and then select the **Incident (2)** tab.

   ![Cases page with the Incident tab selected and the list of incident cases](./media/L04-E1-T1-01-cases-list.png)

1. Find the `FAB - Inbound rule added to depot NSG` incident case with the **Case ID** you wrote down in Lab 2, Task 5, and write it down again (the incident ID that the playbook asks for). Do not use the newer `Allow-SSH-Any` case from Lab 3, Task 8. You need the ID only if the button in the next step is missing.

   > **Note:** The case has the status **Closed** since Lab 2, Task 7. If you don't see it, remove any **Status** or **Priority score** filter from the list. Also look for an incident case named `FAB - Attacker IP seen in Azure activity` from Lab 4, Task 10. If it is there, open its alert and confirm the attacker's IP address entity, and then return to the depot NSG case.

1. Select the case to open it. At the top right of the case page, select **More actions** (the three dots), and then select **Run Agentic Playbook**.

   > **[SCREENSHOT PENDING: lab6-t3s3 | FAB incident case page with the More actions menu open and Run Agentic Playbook highlighted | source: capture]**

1. The menu lists only the playbooks that accept an incident and whose agents are all set up. Select **Investigate attack**, and then select **Start session**.

   > **Note:** Starting agentic playbooks from Defender pages is in preview. If **Run Agentic Playbook** is not on the case page, select **Perception** > **Playbooks**, select **Investigate attack**, and then select **New session**. Enter the incident ID that you wrote down in step 2, and then select **Start session**.

   > **Note:** The case was closed in Lab 2, Task 7, which also resolved its alert. If **Investigate attack** is not offered, or the session ends saying that the incident is resolved, set the case **Status** to **Open**, start the session again, and close the case again after you read the report in step 7.

1. Select **Perception** > **Sessions**. The new **Investigate attack** session shows the status **In progress**. Open it and check that the **Inputs** list shows the FAB incident as a link.

   > **Note:** If the session status changes to **Waiting for input**, open the task that waits, review what the agent asks, and select **Approve** or **Reject**. The **Investigate attack** playbook produces a report and normally does not ask for approval.

1. Return to the FAB incident case page and refresh it. Find the agentic session linked to the case. Agentic sessions appear both in Perception and on the case they started from.

   > **[SCREENSHOT PENDING: lab6-t3s6 | FAB incident case page showing the linked Investigate attack session | source: capture]**

1. The investigation can take 10 to 20 minutes. Continue with Task 4 now, and come back to this step after Task 5. Then open the session from **Perception** > **Sessions**, and in the **Outputs** list select the investigation report. Read **Verdict and summary**, **Affected entities** and **Recommended response actions**. Select **Download** to keep the report for Fabrikam's case record.

   **Expected Output:** A report that names your lab account as the caller that added `Allow-RDP-Any` to `fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/>`, with the caller IP address and the network security group as affected entities. The timeline shows the rule being added in Lab 2, Task 4 and deleted in Lab 2, Task 5. The recommended actions cover steps such as reviewing the account's sign-ins and limiting who can change network security groups.

   > **Note:** The report is AI-generated and may vary. Review it before you share any finding with Fabrikam. If the session status is **Ended with Failures** and it reports that the incident couldn't be found or accessed, the agent identity has no access to the ISOC workspace (for example, if **Allow agents to access Sentinel data** was cleared in Task 1). Note the message and continue.

## Task 4: Check Codename MDASH in Exposure Management

In this task, you will check whether Codename MDASH, the agentic code scanner in Microsoft Defender, is available in Fabrikam's tenant. If Fabrikam adds its own software to the depot systems, Contoso MSS could review AI-validated code findings in the same portal.

> **Note:** Codename MDASH is in preview. A tenant needs approval from Microsoft to take part, and onboarding needs a dedicated Microsoft Foundry resource. In this task, you only look; you do not onboard or scan any code.

1. In the Defender portal, select **Exposure management (1)** > **Initiatives (2)**.

   ![Defender navigation menu with Exposure management expanded and Initiatives highlighted](./media/lab6-t4s1.png)

   > **Note:** In some tenants, **Initiatives** is under **Exposure management** > **Exposure insights**.

1. On the **Domain initiatives** tab, enter `MDASH` in the search box **(1)**. If **Codename MDASH - Agentic code scanner** is listed, select it, and then select **Open initiative page**. If the list shows **We didn't find any matches (2)**, the tenant is not approved for the preview.

   ![Initiatives page with MDASH in the search box and no matches](./media/lab6-t4s2.png)

1. Write down what the page shows:

   - An onboarding flow that starts with the terms and conditions: the tenant can onboard but has not. Do not select the checkbox and do not select **Save**. Accepting the terms needs authority to accept them for Fabrikam. Close the page.
   - Three tabs, **Overview**, **Security recommendations** and **Scans**: the tenant is already onboarded. Select **Scans** and check whether any scans ran in the last 90 days.

   > **Note:** If the initiative is not listed, the tenant is not approved for the preview. Write that down and continue with Task 5.

## Task 5: Prepare Vulnerability Shielding for the Lab VM

In this task, you will prepare Fabrikam's onboarded lab VM for vulnerability shielding. Shielding lets an agent propose temporary controls that block an exploit path on a vulnerable server until a patch is installed, and nothing is enforced until an analyst approves. The Fabrikam CISO wants critical depot devices kept out of automatic shielding until their owner reviews the plan, so you tag the lab VM and exclude that tag from the shielding policies.

> **Note:** Vulnerability shielding is in public preview. It covers server-side remote code execution vulnerabilities on Windows Server devices onboarded to Microsoft Defender for Endpoint, and it needs the Risk Reduction Agent, which you did not set up in Task 1. The tag and the exclusion rule work on any onboarded device.

1. In the Defender portal, select **Assets** > **Devices (1)**.

   ![The Defender navigation menu with Assets expanded and Devices highlighted](./media/lab6-t5s1.png)

1. In the device list, select the lab VM **(1)** that you onboarded in Lab 1, Task 1.

   ![The device inventory list with the lab VM highlighted](./media/lab6-t5s1b.png)

1. On the device page, in the pane on the left, find **OS (1)** and note the operating system. In the preview, shielding applies to Windows Server only.

   ![The device page with the OS field highlighted](./media/lab6-t5s1c.png)

1. In the pane on the left, scroll down and expand **Operational Health (1)**. Check that **Sensor Health Status (2)** is **Active**. Shielding uses the device's recent process and network activity, so it needs an active sensor.

   ![The Operational Health section expanded with Sensor Health Status highlighted](./media/lab6-t5s1d.png)


1. Write down the lab VM's device name, for example `labvm`. Go to **Setup & configuration** > **Settings** > **Microsoft Defender XDR**, and under **Rules**, select **Asset rule management (1)**. Select **Create a new rule (2)**, and then select **Tagging rule**. After you finish the next steps, the rule is listed here **(3)**.

   ![Asset Rule Management with the menu item, Create a new rule and the new FAB-Depot-Critical rule highlighted](./media/lab6-t5s2.png)

1. In **Rule name (1)**, enter `FAB-Depot-Critical`. In **Description (2)**, enter `Tags Fabrikam depot devices that must stay out of automated shielding.` Select **Next (3)**.

   ![Create a new rule page with the rule name, the description and the Next button highlighted](./media/lab6-t5s2d.png)

1. Under **Rule conditions**, select **Select a filter** > **Properties** > **Device name**, select the operator **Equals**, select **Any**, enter the lab VM's device name, and select **Apply**. The condition appears as a row **(1)**. Select **Next (2)**.

   ![Rule conditions with Device name equals labvm and the Next button highlighted](./media/lab6-t5s2f.png)

1. Under **Apply a tag**, in **Create a tag (1)**, enter `FAB-Depot-Critical` and press **Enter**. Select **Next (2)**.

   ![Select actions page with the FAB-Depot-Critical tag and the Next button highlighted](./media/lab6-t5s2h.png)

1. On **Review and finish**, check that **Affected assets** shows one selected device, and then select **Submit (1)**. When **New rule created** appears, select **Done**.

   ![Review and finish page with the Submit button highlighted](./media/lab6-t5s2i.png)

   > **Note:** Tag membership from a rule can take up to 1 hour to update.

1. Under **Automated response**, select **Devices**. Select the **Policy application (1)** tab, and then select **Create rule (2)**. After you finish the next steps, the rule is listed here **(3)**.

   ![Devices automated response with the Policy application tab, Create rule and the new exclusion rule highlighted](./media/lab6-t5s4.png)

1. In **Name (1)**, enter `FAB Exclude critical depot devices from shielding`. In **Description (2)**, enter `Fabrikam depot devices tagged FAB-Depot-Critical stay out of automated shielding.` Keep **Enabled** selected, and select **Next (3)**.

   ![Create new exclusion page with the name, the description and the Next button highlighted](./media/lab6-t5s4b.png)

   > **Note:** The name cannot contain a dash. If you see **Name contains invalid characters**, remove the dash.

1. In **Select tag (1)**, select `FAB-Depot-Critical`, and select **Next (2)**.

   ![Select tag page with the FAB-Depot-Critical tag and the Next button highlighted](./media/lab6-t5s4d.png)

   > **Note:** A new tag can take some time to appear here. If it is not listed, select **Cancel**, wait a few minutes and start again.

1. Under **Disruption actions**, turn on **Application Attack Path Shielding** and **Critical Asset Shielding (1)**. Leave every other control unchanged, and select **Next (2)**.

   ![Configure exclusions page with the two shielding controls turned on and the Next button highlighted](./media/lab6-t5s4e.png)

1. On **Review and submit**, check the **Exclusion configurations (1)**, and then select **Submit (2)**.

   **Expected Output:** The **Policy application** tab lists `FAB Exclude critical depot devices from shielding` with the status **Enabled**, one device and the tag `FAB-Depot-Critical`.

   ![Review and submit page with the exclusion configurations and the Submit button highlighted](./media/lab6-t5s4f.png)

## Task 6: Clean Up the Lab Objects

In this task, you will remove what the simulated attack left behind, and switch off the detections, automation, watchlist, indicator and classification that you built for it. Leave Perception and the ISOC workspace in place; the lab platform removes the environment when your lab ends.

> **Important:** If you have not read the investigation report yet, go back to Task 3, step 7 before you continue.

1. In the Defender portal, select **Investigation & response** > **Detection** > **Analytics**. Select the checkboxes next to `FAB - Inbound rule added to depot NSG` and `FAB - Attacker IP seen in Azure activity` **(1)**, and then select **More options** (**...**) > **Disable (2)**. Confirm that both show the status **Disabled**. Disable them before you delete the depot resource group later in this task: the deletion comes from the attacker's IP address, so the second rule would raise one more incident.

   ![Analytics active rules with the two FAB rules selected and Disable highlighted in the More options menu](./media/lab6-t6s1.png)

1. Select **Automation**, and then select the **Automation rules** tab. Select the checkbox of `FAB - Enrich depot NSG alerts` **(1)**, and then select **Deactivate (2)**, the circle icon in the toolbar.

   ![Automation rules with FAB - Enrich depot NSG alerts selected and the Deactivate icon highlighted](./media/lab6-t6s2b.png)

1. In **Deactivate automation rule**, select **Deactivate (1)**. Confirm that the status shows **Inactive**.

   ![Deactivate automation rule dialog with the Deactivate button highlighted](./media/lab6-t6s2c.png)

1. In the Defender portal, select **Investigation & response** > **Detection** > **Custom detection rules (1)**.

   ![The Defender menu with Investigation and response and Detection expanded and Custom detection rules highlighted](./media/lab6-t6s4a.png)

1. Select the checkbox of `FAB - Recon test command on a device` **(1)**, and then select **Disable (2)** in the toolbar.

   ![The Custom detection rules page with the Recon test command rule selected and the Disable button highlighted](./media/lab6-t6s4b.png)

1. Confirm that the **Status (1)** of the rule shows **Disabled**. The portal can shorten it to **Disabl...**. The rule starts an antivirus scan on every match, so it should not stay on.

   ![The Custom detection rules page with the status of the Recon test command rule showing Disabled](./media/lab6-t6s4c.png)

   > **Note:** The list also shows many **TI Map** rules from the **Threat Intelligence (NEW)** solution that you installed in Lab 4. Leave them as they are.

1. In the Defender portal, select **Threat intelligence** > **Intel explorer (1)**.

   ![The Defender menu with Threat intelligence expanded and Intel explorer highlighted](./media/lab6-t6s5a.png)

1. In the search box **(1)**, enter `FAB - Attacker IP`, and then select the arrow.

   ![Threat intelligence explorer with FAB - Attacker IP entered in the search box](./media/lab6-t6s5b.png)

1. Select the **Indicators** tab **(1)**.

   ![Threat intelligence explorer results with the Indicators tab highlighted](./media/lab6-t6s5c.png)

1. Select the checkbox of your indicator **(1)**, and then select **Delete (2)** in the toolbar.

   ![Indicators list with the indicator selected and the Delete button highlighted](./media/lab6-t6s5d.png)

1. In **Delete objects**, select **Ok (1)**. The list can take a few minutes to update.

   ![Delete objects dialog with the Ok button highlighted](./media/lab6-t6s5e.png)

1. Select **Setup & configuration** > **Data management** > **Watchlist (1)**.

   ![The Defender menu with Setup and configuration and Data management expanded and Watchlist highlighted](./media/lab6-t6s6a.png)

1. Select the checkbox of `FAB-Approved-Changes` **(1)**, and then select **Delete (2)**.

   ![Watchlists page with FAB-Approved-Changes selected and the Delete button highlighted](./media/lab6-t6s6b.png)

1. In **Delete 1 Watchlist (s)**, select **Yes (1)**. The tuned rule from Lab 3 is already disabled (step 1), so nothing reads the watchlist anymore.

   ![Delete 1 Watchlist dialog with the Yes button highlighted](./media/lab6-t6s6c.png)

1. Select **Setup & configuration** > **Settings (1)**.

   ![Defender menu with Setup and configuration expanded and Settings highlighted](./media/lab5-t6s1.png)

1. On **Settings**, select **Microsoft Defender XDR (1)**.

   ![Settings page with Microsoft Defender XDR highlighted](./media/lab5-t6s1x.png)

1. Under **Rules**, select **Critical asset management (1)**.

   ![Microsoft Defender XDR settings with Critical asset management highlighted under Rules](./media/lab5-t6s1b.png)

1. Select the arrow next to **Predefined classifications (1)** to collapse the group, and then select `FAB - Depot critical devices` **(2)** under **Custom**. You created it in Lab 5, Task 6.

   ![Critical asset management list with the predefined group collapsed and the FAB - Depot critical devices row highlighted under Custom](./media/lab6-t6s7c.png)

1. In the pane that opens, select **Delete (1)**.

   ![The FAB - Depot critical devices pane with the Delete button highlighted](./media/lab6-t6s7d.png)

1. In **Are you sure you want to delete this classification?**, select **Yes (1)**.

   ![Delete classification confirmation with the Yes button highlighted](./media/lab6-t6s7e.png)

   > **Note:** The other Lab 5 changes clean themselves up: the exception expires, and the remediation activity and the Secure Score status are only records. You can keep the `FAB - Incident handover` promptbook from Lab 4, Task 11 for later use. The asset rule `FAB-Depot-Critical`, the shielding exclusion rule from Task 5 and the alert tuning change from Lab 4, Task 8 also stay in place; the lab platform removes them with the environment.

1. In a new browser tab, go to `https://portal.azure.com` and sign in with the same account if asked. In the search box at the top of the portal, enter `Resource groups`, and then under **Services**, select **Resource groups (1)**.

   ![Azure portal search results for Resource groups with Resource groups highlighted under Services](./media/lab6-t6s8a.png)

1. In the list, select `fab-depot-rg-<inject key="DeploymentID" enableCopy="false"/>` **(1)**.

   ![Resource groups list with the depot resource group highlighted](./media/lab6-t6s8b.png)

1. On the **Resources** tab, select **Delete resource group (1)** in the toolbar. If the toolbar shows only an ellipsis (**...**) next to **Manage view**, select the ellipsis first, and then select **Delete resource group**.

   ![Resource group Overview with the Delete resource group button highlighted in the toolbar](./media/lab6-t6s8c.png)

1. In **Enter resource group name to confirm deletion (1)**, enter `fab-depot-rg-<inject key="DeploymentID" enableCopy="false"/>`, and then select **Delete (2)**.

   ![Delete a resource group pane with the resource group name entered and the Delete button highlighted](./media/lab6-t6s8.png)

1. In **Delete confirmation**, select **Delete (1)**. The deletion continues in the background.

   ![Delete confirmation dialog with the Delete button highlighted](./media/lab6-t6s8d.png)

1. In the Azure portal tab, in the search box at the top of the portal, enter `Microsoft Entra ID`, and then under **Services**, select **Microsoft Entra ID (1)**.

   ![Azure portal search results with Microsoft Entra ID highlighted under Services](./media/lab2-t2s1a.png)

1. In the left menu, under **Manage (1)**, select **App registrations (2)**.

   ![Microsoft Entra ID left menu with Manage and App registrations highlighted](./media/lab2-t2s1b.png)

1. On the **All applications** tab, select `FAB-Graph-Integration` **(1)**.

   ![App registrations list with FAB-Graph-Integration highlighted](./media/lab6-t6s9a.png)

1. In the left menu, under **Manage (1)**, select **Certificates & secrets (2)**.

   ![App left menu with Manage and Certificates and secrets highlighted](./media/lab2-t2s4a.png)

1. On the **Client secrets** tab, select the **Delete (1)** icon (the bin) in the row of the `FAB playbooks` secret. If you created more than one secret with that description, delete each of them.

   ![Client secrets list with the Delete icon of the FAB playbooks secret highlighted](./media/lab6-t6s9b.png)

1. In **Are you sure you want to delete this client secret?**, select **Yes (1)**. The secret can update every alert in the tenant, so no unused copy should stay valid.

   ![Delete client secret confirmation with the Yes button highlighted](./media/lab6-t6s9c.png)

1. In the Defender portal, select **Perception** > **Insights**, and then select **Cost and Usage**. Review **Spend to date** for the current period.

   > **Note:** Cost data can be delayed by up to 24 hours, so the lab's sessions may not appear yet. Perception pay-as-you-go billing on the lab subscription stops when the lab environment is removed. Do not remove the agents or the agent identities.

## Review

In this lab, you completed the following:

- Set up Microsoft Perception with pay-as-you-go billing on the lab subscription, the Defender for Endpoint workload connected, and three agents in use.
- Ran the Triage Agent on a Fabrikam endpoint alert and reviewed its verdict and reasoning.
- Started the **Investigate attack** playbook from the depot NSG incident case and read the investigation report.
- Checked whether Codename MDASH is available in Fabrikam's tenant.
- Tagged the lab VM and excluded critical depot devices from vulnerability shielding policies.
- Disabled the FAB analytics rules, the automation rule and the custom detection, deleted the indicator, the watchlist, the critical asset classification, the depot resource group and the client secret, and checked Perception spending.

You can now tell the CISO that agents can triage supported alerts and investigate Fabrikam's incident cases around the clock, each under its own identity and billed pay as you go, while Contoso MSS analysts review the verdicts and approve every high-impact action.

## You have successfully completed the lab
