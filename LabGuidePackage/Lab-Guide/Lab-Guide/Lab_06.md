# Lab 6 - Run agentic security operations with Microsoft Perception

### Estimated Duration: 90 Minutes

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

In this task, you will set up Microsoft Perception in Fabrikam's tenant, so that agents can work on Fabrikam's alerts and incident cases. You first give your account the Security Administrator role that the setup needs, turn on pay-as-you-go billing on the lab's Azure subscription, connect the security workloads, and set up only the agents that this lab uses.

1. In Microsoft Edge on the lab VM, go to `https://security.microsoft.com`. If you are asked to sign in, sign in the same way as in Lab 1, Task 1, with the following credentials:

   - **Email:** <inject key="AzureAdUserEmail" enableCopy="true"/>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword" enableCopy="true"/>

1. Perception setup needs the Security Administrator role, and your lab account has only the Global Administrator role. In a new Microsoft Edge tab, go to `https://entra.microsoft.com`. If you are asked to sign in, use the same credentials as in the previous step.

1. In the left navigation menu, under **Entra ID**, select **Roles & admins (1)**.

   ![Microsoft Entra admin center navigation menu with Roles & admins highlighted](./media/lab6-t1r1.png)

1. On the **Administrative roles** page, in the search box **(1)**, enter `Security Administrator`.

   ![Administrative roles page with the search box highlighted](./media/lab6-t1r2.png)

1. In the list, select **Security Administrator (1)**.

   ![Administrative roles list with Security Administrator highlighted](./media/lab6-t1r3.png)

   > **Note:** If the **Assignments** page that opens already lists your account **ODL_User <inject key="DeploymentID" enableCopy="false"/>**, your account already has the role. Skip the next four steps and continue with the step that starts with **Go back to the Defender portal tab**.

1. On the **Security Administrator | Assignments** page, select **Add assignments (1)**.

   ![Security Administrator Assignments page with Add assignments highlighted](./media/lab6-t1r4.png)

1. In the pane that opens, select the check box **(1)** next to your account, **ODL_User <inject key="DeploymentID" enableCopy="false"/>**. Do not select any other account or agent.

   ![Add assignments pane with the check box next to your account highlighted](./media/lab6-t1r5.png)

1. Check that the **Selected** list shows only your account **(1)**, and then select **Add (2)**.

   ![Add assignments pane with the Selected list and the Add button highlighted](./media/lab6-t1r6.png)

1. Check that the **Assignments** page now lists your account **(1)**.

   **Expected Output:** The **Security Administrator | Assignments** page lists your account with the type **User** and the scope **Directory**.

   ![Security Administrator Assignments page with the row of your account highlighted](./media/lab6-t1r7.png)

1. Go back to the Defender portal tab (`security.microsoft.com`), and refresh the page by pressing **F5**.

1. If the menu is collapsed, select **Show navigation**. In the left navigation menu, select **Perception (1)**.

   ![Defender portal navigation menu with Perception highlighted](./media/lab6-t1s2.png)

   > **Note:** If the menu has no **Perception** item, the tenant has no Microsoft Defender P2 workload yet. Contact CloudLabs support at cloudlabs-support@spektrasystems.com and continue with Task 4. If the page says **Ask your administrator to set up Perception**, refresh the page and try again. If the message stays, contact CloudLabs support at cloudlabs-support@spektrasystems.com. If Perception opens on the **New Chat** page, Perception is already set up: go to the step that starts with **In Perception, select Agents** and check the agents.

1. On the **Get Perception ready for your team** page, select **Set up Perception (1)**.

   ![Get Perception ready for your team page with Set up Perception highlighted](./media/lab6-t1s3.png)

1. In **Step 1 of 3: Set up pay as you go**, check that **Pay as you go setup name (1)** is filled in, and that **Cloud subscription (2)** shows the lab subscription.

   ![Set up pay as you go page with the setup name and the cloud subscription highlighted](./media/lab6-t1s4.png)

1. Select **Estimate costs (1)**.

   ![Set up pay as you go page with Estimate costs highlighted](./media/lab6-t1s5a.png)

1. In the **Estimate Costs** window, go to the **Alerts triaged** row and enter `1100` in **Monthly units (1)** (Fabrikam's alerts in a month). Leave `0` in the other rows. Review the **Estimated total monthly cost (2)**, and then select **X** to close the window and return to the setup page.

   **Expected Output:** The total is about **$550.00 per month**, with an estimated range of **$363.00–$726.00**. Your figures can differ slightly.

   ![Estimate Costs window with 1100 alerts triaged and the estimated total monthly cost highlighted](./media/lab6-t1s5.png)

   > **Note:** The estimate gives Contoso MSS a starting figure for a budget. It does not change anything in the tenant.

1. Leave **Billing data location** and **Resource group** as they are, and then select **Enable pay as you go (1)**.

   ![Set up pay as you go page with Enable pay as you go highlighted](./media/lab6-t1s6.png)

   > **Note:** Perception is blocked in all its experiences, including chat and sessions, until pay as you go is set up. If you get a permissions error for the subscription, contact CloudLabs support at cloudlabs-support@spektrasystems.com before you continue.

1. When the message **Pay as you go is enabled for the selected subscription** appears, select **Next (1)**.

   ![Pay as you go confirmation with Next highlighted](./media/lab6-t1s6b.png)

1. In **Step 2 of 3: Connect security workloads**, check the **Defender RBAC status** column. **Microsoft Defender for Endpoint & Defender Vulnerability Management (1)** must show **Active**. Agents can work only with data from workloads where Microsoft Defender unified role-based access control (RBAC) is active. When it does, select **Next (2)**.

   **Expected Output:** **Microsoft Defender for Endpoint & Defender Vulnerability Management** shows **Active**. **Microsoft Defender for Identity** and **Microsoft Sentinel** show **Not active**, and you leave them as they are.

   ![Connect security workloads page with the Endpoint row and Next highlighted](./media/lab6-t1s7.png)

   > **Note:** If **Microsoft Defender for Endpoint & Defender Vulnerability Management** does not show **Active**, select **Manage Defender RBAC**. Turn on the toggle for **Microsoft Defender for Endpoint & Defender Vulnerability Management**, select **Activate** in the confirmation message, return to the setup page, and then select **Next**. Do not activate the **Microsoft Sentinel** workload here. The agents reach the ISOC workspace through the **Allow agents to access Sentinel data** setting in the next step, and the automation you built in Lab 2 keeps its current permissions.

1. In **Step 3 of 3: Set up agents**, all agents are selected when the page opens. Keep these three agents selected and clear every other agent:

   - **Attack Investigation Agent (1)** (runs the **Investigate attack** playbook in Task 3)
   - **Threat Intelligence Agent (2)** (works with the threat intelligence you reviewed in Lab 4)
   - **Triage Agent (3)** (used in Task 2)

   Red team agents, such as the **Recon Agent**, also need more configuration after setup. You can set up any agent later from the **Agents** page. The **Web App Risk Reduction Agent** stays selected and grayed out. Leave it as it is. It needs more configuration after setup, and this lab does not use it.

   ![Set up agents page with the Attack Investigation Agent, Threat Intelligence Agent and Triage Agent selected](./media/lab6-t1s9.png)

1. Under **User and agent permissions**, keep these three settings selected:

   - **Dynamically grant run access to qualified users (1)**, so that your account can run the agents with the permissions it already has.
   - **Allow agents to access all device groups (2)**, so that agents can read the lab VM's data.
   - **Allow agents to access Sentinel data (3)**, so that agents can read the depot NSG alert in the ISOC workspace.

   ![User and agent permissions with the three settings selected](./media/lab6-t1s10.png)

1. Select **Set up agents**. The agents are set up one at a time, and each agent shows its status. Wait until all three agents finish.

   **Expected Output:** Each of the three agents shows **Ready**, and the message **3 agents set up (1)** appears.

   ![Set up agents page with all three agents Ready and the 3 agents set up message highlighted](./media/lab6-t1s11.png)

   > **Note:** If an agent can't be set up, a message names it. Select that agent and select **Set up agents** again. If the device group access step fails, setup could not create the security group it uses for device groups. Contact CloudLabs support at cloudlabs-support@spektrasystems.com, and continue as long as the **Triage Agent** and the **Attack Investigation Agent** are set up.

   > **Note:** The message **No MDE device groups were found. Device-group assignment was skipped.** under **Allow agents to access all device groups**, and the warning **Set up these agents from the Agents page after signup: Web App Risk Reduction Agent**, are expected. Ignore both.

   > **Important:** Setup creates Microsoft Entra agent identities and agent users in the tenant, and the agents run under them. Do not disable or delete these identities in the Microsoft Entra admin center. If an agent's identity is disabled or blocked, its sessions fail.

1. When setup finishes, select **Start Perception (1)**. Perception opens.

   ![Set up agents page with Start Perception highlighted](./media/lab6-t1s12.png)

1. In Perception, select **Agents (1)**.

   ![Perception menu with Agents highlighted](./media/lab6-t1s13.png)

1. Confirm that the **Attack Investigation Agent**, the **Threat Intelligence Agent** and the **Triage Agent** are listed under **Agents in use (1)** with the status **Active**, and that the agents you cleared are listed under **Ready for setup (2)**. Select **Show more (3)** to see all of them.

   ![Agents page with the three agents in use, the cleared agents ready for setup and Show more highlighted](./media/lab6-t1s14.png)

## Task 2: Run the Triage Agent on a Fabrikam Alert

In this task, you will let the Triage Agent give a verdict on a Fabrikam alert with no analyst involved. This is the work that sits unread overnight today: 62% of Fabrikam's alerts are closed without investigation.

> **Note:** The Triage Agent works only on supported alert types, such as **Email reported by user as malware or phish**. Alerts from custom analytics rules, such as `FAB - Inbound rule added to depot NSG`, and the endpoint test alerts from Lab 1 are not on that list. In this task, you use the reported email alert from Lab 4, Task 8. You investigate the depot NSG incident case with a different agent in Task 3.

1. In the Defender portal, select **Investigation & response** > **Incidents & alerts** > **Alerts (1)**.

   ![Defender portal navigation menu with Alerts highlighted under Incidents and alerts](./media/lab6-t2a1.png)

1. In the alert list, open the alert **Email reported by user as malware or phish (1)** that you found in Lab 4, Task 8.

   **Expected Output:** The alert usually shows **Resolved** and the investigation state **No threats found**, because Defender's automated investigation can close it before the Phishing Triage Agent sees it.

   ![Alerts list with the Email reported by user as malware or phish alert highlighted](./media/lab6-t2a2.png)

   > **Note:** If the alert is not in the list, select **Reset all** to clear the filters. If it is still missing, contact CloudLabs support at cloudlabs-support@spektrasystems.com.

   > **Note:** In testing, a session on a resolved alert gave no verdict. You set the alert to **In progress** in the next steps. If the alert already shows **In progress**, skip to step 6.

1. In the alert pane, select **Manage alert (1)**.

   ![Alert pane with the status Resolved and Manage alert highlighted](./media/lab6-t2a3.png)

1. In the **Manage alert** pane, open the **Status** list, and then select **In progress (1)**.

   ![Manage alert pane with the Status list open and In progress highlighted](./media/lab6-t2a4.png)

1. Select **Save (1)**.

   ![Manage alert pane with the status In progress and Save highlighted](./media/lab6-t2a5.png)

1. In the left menu, select **Perception (1)**.

   ![Defender navigation menu with Perception highlighted](./media/lab6-t2s0.png)

1. In the Perception menu, select **Agents (1)**.

   ![Perception menu with Agents highlighted](./media/lab6-t2s1a.png)

1. Under **Agents in use**, select **View as cards (1)**.

   ![Agents in use list with View as cards highlighted](./media/lab6-t2s1.png)

1. On the **Triage Agent** card, select **Go to agent (1)**.

   ![Agents in use cards with Go to agent highlighted on the Triage Agent card](./media/lab6-t2s1b.png)

1. Check that the **Triage Agent** page opens on the **Overview (1)** tab.

   ![Triage Agent page with the Overview tab highlighted](./media/lab6-t2s1c.png)

1. Scroll down and review the **Identity (1)** and the **Permissions (2)** that the agent uses. This identity, not your account, appears on the alerts that the agent works on.

   ![Triage Agent overview with the Identity and Permissions sections highlighted](./media/lab6-t2s2.png)

   > **Note:** The identity of the **Triage Agent** is named **Phishing Triage Agent**.

1. In the Perception menu, select **Sessions (1)**.

   ![Perception menu with Sessions highlighted](./media/lab6-t2s3.png)

1. Select **New session (1)**.

   ![Sessions page with New session highlighted](./media/lab6-t2s3b.png)

1. In **What would you like your agents to do?**, select the **Triage alert (1)** playbook.

   ![Playbook list with Triage alert highlighted](./media/lab6-t2s4.png)

1. In the **Alert (1)** box, enter `Suspicious Powershell`, and then select the **[Test Alert] Suspicious Powershell commandline** option from the list.

   **Expected Output:** The message **This alert isn't supported yet. Try a different supported alert, or view the supported alerts.** appears.

   ![Triage alert dialog with the Alert box and the unsupported alert message highlighted](./media/lab6-t2s5.png)

   > **Note:** The agent triages only the alert types on its supported list. The PowerShell test alert from Lab 1 is not one of them, so Perception refuses it before the session starts.

1. In the **Alert (1)** box, enter `Email reported` (replace any text there), select **Email reported by user as malware or phish** from the list, and then select **Start session (2)**.

   ![Triage alert dialog with the reported email alert selected and Start session highlighted](./media/lab6-t2s6.png)

   > **Note:** If the list shows more than one **Email reported by user as malware or phish** alert, select the one that you opened in step 2.

1. Check that the session shows the status **In progress (1)**. Watch the agent's messages in **Session activity (2)** and its work in **Tasks (3)** on the right.

   ![Triage alert session page with the status, Session activity and Tasks highlighted](./media/lab6-t2s7.png)

   > **Note:** A Triage Agent session takes up to about 30 minutes (24 to 26 minutes in testing), and for the first minutes it shows no findings. Do not stop the session, and do not start another session while it runs. In testing, Triage sessions that ran at the same time as an **Investigate attack** session failed.

1. Wait until the status changes to **Completed (1)**.

   ![Session page header with the status Completed highlighted](./media/lab6-t2s8.png)

1. In the **Summary** pane, read the classification **(1)** and the key findings. In **Contents**, check that **Tasks (2)** shows **1/1**.

   **Expected Output:** The summary states the classification, for example **False Positive**, with the key findings that support it. The verdict and wording are AI-generated and can vary.

   ![Session summary with the classification and the Tasks list highlighted](./media/lab6-t2s9.png)

   > **Note:** If the summary says that the Triage Agent failed to classify the alert, or the session reports that it could not start triage, check that no other session is running and that the alert shows **In progress** (if it does not, repeat steps 1 to 5), and then start one new session from step 12, and skip step 15.

1. In the **Ask about this session (1)** box, enter the following question, and then press **Enter**:

   ```
   Why did you reach this verdict, and what evidence would change it?
   ```

   **Expected Output:** After a short time, the agent answers **(2)** in **Session activity**. The answer ends with **Remaining uncertainty** and **What would change it**. The wording is AI-generated and can vary.

   ![Session chat with the Ask about this session box and the agent's answer highlighted](./media/lab6-t2s10.png)

## Task 3: Run an Agentic Playbook from the Incident Case

In this task, you will start an autonomous tier-2 investigation of the depot NSG incident case from Lab 2, Task 5, which you closed in Lab 2, Task 7. The Fabrikam CISO wants to know whether the attacker did anything else, and the **Investigate attack** playbook answers that with a verdict, a timeline and recommended actions.

1. In the Defender portal, select **Cases (1)**, and then select the **Incident (2)** tab.

   ![Cases page with the Incident tab selected and the list of incident cases](./media/lab6-t3s1.png)

1. If you have not yet confirmed the `FAB - Attacker IP seen in Azure activity` case from Lab 4, Task 11, it is in this list now, with the severity **Medium**. Select the case name **(1)** with the highest **Case ID**, check its alert as in Lab 4, Task 11, and then select **Cases** > **Incident** to return to the list. If you already checked this case in Lab 4, Task 11, go to step 3.

   ![Incident list with the name of the newest Attacker IP case highlighted](./media/lab6-t3s1b.png)

   > **Note:** If a case is missing, remove any **Status** or **Priority score** filter from the list.

1. Find the `FAB - Inbound rule added to depot NSG` incident case with the **Case ID** you wrote down in Lab 2, Task 5, and then select its name **(1)**. Select the name itself: selecting elsewhere in the row opens a side pane instead of the case.

   ![Incident list with the name of the depot NSG case highlighted](./media/lab6-t3s2.png)

   > **Note:** The case has the status **Closed** since Lab 2, Task 7. Do not use the newer cases with the same name from Lab 3, Task 8, which have a higher **Case ID**.

1. At the top right of the case page, select **More actions (1)** (the three dots).

   ![Case page header with the More actions button highlighted](./media/lab6-t3s3a.png)

   > **Note:** Starting agentic playbooks from Defender pages is in preview. If **Run agentic playbook** is not in the menu, select **Perception** > **Sessions** > **New session**, select the **Investigate attack** playbook, and enter `FAB - Inbound rule added to depot NSG` in **Incident or alert**. Select the entry that starts with `Incident:` and whose number is the **ID** at the start of the case title, and then select **Start session**. The session page opens. Continue with step 10.

1. Select **Run agentic playbook (1)**.

   ![More actions menu with Run agentic playbook highlighted](./media/lab6-t3s3.png)

1. The **Investigate attack** playbook opens with the case already filled in. Check that **Incident or alert (1)** shows the name of the case with the **ID** from the case title in front of it, for example `Incident: 1 - FAB - Inbound rule added to depot NSG`, and then select **Start session (2)**.

   **Expected Output:** The message **Investigation started. Agent status will appear on this case.** appears at the top right of the page.

   ![Investigate attack dialog with the incident and Start session highlighted](./media/lab6-t3s4.png)

1. In the left menu, select **Perception (1)**.

   ![Defender navigation menu with Perception highlighted](./media/lab6-t3s5c.png)

1. In the Perception menu, select **Sessions (1)**.

   ![Perception menu with Sessions highlighted](./media/lab6-t3s5a.png)

1. Check that the new **Investigate attack** session is in the **In progress** column, and then select the session **(1)**.

   ![Sessions page with the Investigate attack session in the In progress column highlighted](./media/lab6-t3s5.png)

1. Check that the **Inputs** list **(1)** shows the FAB incident as a link.

   ![Session page with the Inputs list highlighted](./media/lab6-t3s5b.png)

1. Return to the depot NSG case: select **Cases**, select the **Incident** tab, and then select the name of the case, as in step 3. On the case page, select **Activities (1)**.

   **Expected Output:** The top two rows **(2)** show **Linked Session Ids changed from Not set to** and the ID of your session, and **System Tags changed from [] to [Agent]**. Agentic sessions appear both in Perception and on the case that they started from.

   ![Case Activities list with the linked session and Agent tag rows highlighted](./media/lab6-t3s6.png)

1. The investigation takes 30 to 35 minutes. Continue with Task 4 now, and return to step 13 after Task 5.

1. Select **Perception** > **Sessions**, open the **Investigate attack** session, and wait until the status shows **Completed (1)**.

   ![Session page header with the status Completed highlighted](./media/lab6-t3s7.png)

   > **Note:** If the session status is **Ended with Failures** and it reports that the incident couldn't be found or accessed, the agent identity has no access to the ISOC workspace, for example if **Allow agents to access Sentinel data** was cleared in Task 1. Note the message and continue with Task 6. If that does not apply, check that no other session was running, and then start a new session from step 1.

1. In the **Summary** pane, read the classification **(1)** in the first sentence and the **Key findings** below it.

   **Expected Output:** The summary states the classification of the incident, for example **True Positive**, and the confidence. The verdict and wording are AI-generated and can vary.

   ![Session summary with the classification sentence highlighted](./media/lab6-t3s8.png)

1. In **Contents**, under **Outputs**, select **Report (1)**.

   ![Contents list with the Report output highlighted under Outputs](./media/lab6-t3s9.png)

1. Read the **Verdict (1)** at the top of the report, and then scroll down to the **Summary**, the attack graph and the **Timeline**.

   **Expected Output:** The report starts with **Incident Classification**, **Incident Determination** and **Confidence**, for example **True Positive**, **Security testing** and **Medium**. The summary names your lab account and the depot network security group, and the timeline lists the rule changes, such as the `allow-rdp-any` rule. The report is AI-generated and can vary.

   ![Investigation report with the Verdict highlighted](./media/lab6-t3s10.png)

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

> **Important:** If Perception is set up and you have not finished Task 3, go back to Task 3, step 13 before you continue.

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

1. In the Defender portal, select **Perception** > **Insights**, and then select **Cost & Usage**. Review **Spend to date** for the current period.

   > **Note:** Cost data can be delayed by up to 24 hours, so the lab's sessions may not appear yet. Perception pay-as-you-go billing on the lab subscription stops when the lab environment is removed. Do not remove the agents or the agent identities.

## Review

In this lab, you completed the following:

- Gave your account the Security Administrator role and set up Microsoft Perception with pay-as-you-go billing on the lab subscription, the Defender for Endpoint workload connected, and three agents in use.
- Ran the Triage Agent on the reported email alert and reviewed its verdict and reasoning.
- Started the **Investigate attack** playbook from the depot NSG incident case and read the investigation report.
- Checked whether Codename MDASH is available in Fabrikam's tenant.
- Tagged the lab VM and excluded critical depot devices from vulnerability shielding policies.
- Disabled the FAB analytics rules, the automation rule and the custom detection, deleted the indicator, the watchlist, the critical asset classification, the depot resource group and the client secret, and checked Perception spending.

You can now tell the CISO that agents can triage supported alerts and investigate Fabrikam's incident cases around the clock, each under its own identity and billed pay as you go, while Contoso MSS analysts review the verdicts and approve every high-impact action.

## You have successfully completed the lab
