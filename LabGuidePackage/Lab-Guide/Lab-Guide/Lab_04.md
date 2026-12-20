# Lab 4 - Hunt threats and investigate with Security Copilot

### Estimated Duration: 90 Minutes

## Overview

> **Scenario:** "There's news about an actor going after transportation companies. Are we exposed, and how do three analysts keep up with 1,100 alerts a month?" - CISO, Fabrikam Logistics

Fabrikam's CISO wants two answers before Monday: whether Void Blizzard, an actor that targets transportation companies, has touched Fabrikam, and how Contoso MSS keeps up with Fabrikam's alert volume. In this lab, you set up the Threat Intelligence Briefing Agent, profile Void Blizzard, hunt for Microsoft's indicators in Fabrikam's Azure activity and device data, and check emerging threats against the lab VM. You then check Fabrikam's Security Copilot capacity, investigate the endpoint incident from Lab 1 with Copilot, write a hunting query in plain language, and let the Security Alert Triage Agent triage a reported phishing email. Finally, you turn the IP address behind the depot NSG attack from Lab 2 into a Fabrikam threat indicator with a rule that watches for it, and save the questions an analyst asks at every shift handover as a Security Copilot promptbook. In Lab 5, Reduce Fabrikam's exposure, you act on the exposure that these findings point to.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Set up Security Copilot and the Threat Intelligence Briefing Agent
- Task 2: Profile Void Blizzard in Intel explorer and threat analytics
- Task 3: Hunt for Void Blizzard indicators in Fabrikam's data
- Task 4: Check emerging threats against the lab VM
- Task 5: Check Fabrikam's Security Copilot capacity
- Task 6: Investigate the endpoint incident with Copilot in Defender
- Task 7: Write a hunting query in plain language
- Task 8: Triage a reported phishing email with the Security Alert Triage Agent
- Task 9: Act on the threat intelligence brief and review the Dynamic Threat Detection Agent
- Task 10: Turn the attacker's IP address into threat intelligence
- Task 11: Build a Fabrikam handover promptbook in Security Copilot
- Task 12: Delete the Security Copilot capacity

## Task 1: Set Up Security Copilot and the Threat Intelligence Briefing Agent

In this task, you will check which threats Microsoft rates as most relevant to Fabrikam, set up Security Copilot capacity for Fabrikam's tenant, and set up the Threat Intelligence Briefing Agent so that a brief tailored to a transportation company is ready when you return to it in Task 9.

1. In Microsoft Edge on the lab VM, go to `https://security.microsoft.com`. If you are asked to sign in, sign in the same way as in Lab 1, Task 1, with the following credentials:

   - **Email:** <inject key="AzureAdUserEmail" enableCopy="true"/>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword" enableCopy="true"/>

1. In the left navigation menu, select **Threat intelligence (1)**, and then select **Overview (2)**.

   ![Defender portal left menu with Threat intelligence and Overview highlighted](./media/lab4-t1s2.png)

1. Review the cards that rank threats for Fabrikam: **High-impact threats (1)**, **Latest threats (2)**, **Highest exposure threats (3)** and **Threat articles (4)**. Now that the lab VM is onboarded, **Highest exposure threats** can list threats that match its software. If it still asks you to get Defender for Endpoint, the first vulnerability assessment of the lab VM has not finished yet.

   ![Threat intelligence overview with the High-impact threats, Latest threats, Highest exposure threats and Threat articles cards highlighted](./media/lab4-t1s3.png)

1. On the **Latest threats** card, select **Industry (1)**. In **Search options**, enter `Transportation`, and then select **Transportation Systems (2)**. The card now shows only threats that target transportation companies like Fabrikam.

   ![Latest threats card with the Industry filter open and Transportation Systems selected](./media/lab4-t1s4.png)

   The **Threat Intelligence Briefing Agent** card on this page needs Security Copilot capacity in the tenant. Fabrikam's tenant has none yet, so you set it up in the next steps.

1. Open a new browser tab and go to `https://securitycopilot.microsoft.com`. On **Welcome to Microsoft Security Copilot**, select **Get started (1)**.

   ![Welcome to Microsoft Security Copilot page with the Get started button highlighted](./media/lab4-t1c1.png)

   > **Note:** The setup pages of Security Copilot are shown in dark mode. You can choose the theme only after setup.

1. On **Workspace info**, enter `Fabrikam-Copilot-Workspace` in **Workspace name (1)**, select **United States** in **Data storage location (2)**, and then select **Continue (3)**.

   ![Workspace info page with the workspace name, United States and the Continue button highlighted](./media/lab4-t1c2.png)

   > **Note:** **Getting ready for you...** can show for a minute, and then **Welcome to Microsoft Security Copilot** can open again. If it does, select **Get started** again. The next page is **Set up your security capacity**.

1. On **Set up your security capacity**, enter the following values:

   | Setting | Value |
   | --- | --- |
   | **Azure Subscription (1)** | Select the lab subscription |
   | **Resource group (2)** | **ODL-MSPISOC-<inject key="DeploymentID" enableCopy="false"/>** |
   | **Capacity name (3)** | `FAB-Copilot-<inject key="DeploymentID" enableCopy="false"/>` |
   | **Prompt evaluation location (4)** | **United States** |
   | **Capacity region (5)** | Keep the region that is filled in, for example **US East** |

   ![Set up your security capacity page with the subscription, resource group, capacity name, prompt evaluation location and capacity region highlighted](./media/lab4-t1c3a.png)

1. Under **Select the number of units**, keep **1** in **Provisioned security compute units per hour (1)**, turn off **Use overage units when needed (2)**, select the check box to acknowledge the terms **(3)**, and then select **Continue (4)**.

   ![Number of units set to 1, overage units turned off, the terms check box selected and the Continue button highlighted](./media/lab4-t1c3b.png)

   > **Important:** One provisioned security compute unit (SCU) is billed at about 4 USD for every hour that the capacity exists, whether you use it or not. Keep overage off here. In Task 5, you allow up to two overage units per hour, which are billed at about 6 USD each only when Copilot needs more than one unit in an hour. You delete the capacity at the end of this lab, in Task 12.

1. On **Help improve Copilot**, keep the settings and select **Continue (1)**.

   ![Help improve Copilot page with the Continue button highlighted](./media/lab4-t1c4.png)

1. On **Copilot's access and storage of Microsoft 365 service data**, select **Continue (1)**.

   ![Copilot access and storage of Microsoft 365 service data page with the Continue button highlighted](./media/lab4-t1c5.png)

1. On **Logging audit data in Microsoft Purview**, select **Skip (1)**. Audit logging is not set up in the lab tenant, as the warning on the page says.

   ![Logging audit data in Microsoft Purview page with the Skip button highlighted](./media/lab4-t1c6.png)

1. On **Assign roles**, under **Contributors**, select **No one. Add them later (1)**, and then select **Continue (2)**. Your account is an owner already, through the Global Administrator role.

   ![Assign roles page with No one. Add them later and the Continue button highlighted](./media/lab4-t1c7.png)

   > **Note:** Keep **No one. Add them later**. If you select recommended contributor roles, setup can fail in a new tenant.

1. On **You're all set**, check that **Capacity name (1)** shows `FAB-Copilot-<inject key="DeploymentID" enableCopy="false"/>`, and then select **Finish (2)**. Keep this tab open: you use Security Copilot again in Task 5.

   ![You're all set page with the capacity name and the Finish button highlighted](./media/lab4-t1c8.png)

1. Switch to the Microsoft Defender tab and reload the **Threat intelligence overview** page. On the **Threat Intelligence Briefing Agent** card, select **Set up agent (1)**.

   ![Threat Intelligence Briefing Agent card with the Set up agent button highlighted](./media/lab4-t1s5.png)

   > **Note:** If the card still shows **No access**, wait two minutes and reload the page. If it still shows **No access**, contact CloudLabs support at cloudlabs-support@spektrasystems.com and continue with Task 2. Task 9 tells you what to do without a brief.

1. Review the agent details, and then select **Next (1)**.

   ![Threat Intelligence Briefing Agent details with the Next button highlighted](./media/lab4-t1s6.png)

1. Wait while setup creates the agent and its own identity in Microsoft Entra ID. Under **Agent role**, select **Create a dedicated role (1)**, and then select **Continue (2)**. The **Choose a role** list is empty in a new tenant.

   ![Set up the agent page with Create a dedicated role and the Continue button highlighted](./media/lab4-t1s7.png)

   > **Note:** The agent works under this identity and role, not under your user account. It keeps working in the background after you sign out, with only the permissions that the role grants.

1. When **The agent is active** appears, select **Manage agent (1)**.

   ![The agent is active dialog with Manage agent highlighted](./media/lab4-t1s8.png)

1. In the settings list, under **Threat Intelligence Briefing Agent**, select **Configuration (1)**.

   ![Settings list with Configuration under Threat Intelligence Briefing Agent highlighted](./media/lab4-t1s9a.png)

1. Set the details that tailor the brief to Fabrikam, keep the other values, and then select **Save configuration (3)**:

   - **Industry (1):** `Transportation`
   - **Email (2):** <inject key="AzureAdUserEmail" enableCopy="true"/>

   ![Briefing agent configuration with Industry, Email and the Save configuration button highlighted](./media/lab4-t1s9.png)

   **Expected Output:** The message **Configuration saved successfully** appears. **Scheduled Runs** stays turned on with a **Poll Interval (days)** of `7`.

1. Select **Threat intelligence** > **Overview**. The agent card is now named **Executive summary by Threat Intelligence Briefing Agent**. Select **Run agent (1)** once to generate Fabrikam's first brief. **View full brief** stays unavailable until the run finishes, which takes several minutes. Do not wait. Continue with Task 2. You read the brief in Task 9.

   ![Executive summary by Threat Intelligence Briefing Agent card with the Run agent button highlighted](./media/lab4-t1s10.png)

   > **Note:** Each run uses Security Compute Units (SCUs) from Fabrikam's Security Copilot capacity, so select **Run agent** only once. The agent identity has no Defender for Endpoint permissions in this lab, so the exposure section of the brief can say that exposure data is not available. That is expected.

## Task 2: Profile Void Blizzard in Intel Explorer and Threat Analytics

In this task, you will profile Void Blizzard in Intel explorer and read its threat analytics report against Fabrikam's own assets, so that you can tell the CISO what the actor does and whether any Fabrikam asset shows signs of it.

1. Select **Threat intelligence (1)** > **Intel explorer (2)**. The page is titled **Threat intelligence explorer**. If a **Copilot** pane opens on the right, close it.

   ![Defender portal left menu with Threat intelligence and Intel explorer highlighted](./media/lab4-t2s1.png)

1. In the search box **(1)**, enter `Void Blizzard` and press **Enter**.

   ![Threat intelligence explorer with Void Blizzard entered in the search box](./media/lab4-t2s2.png)

   > **Note:** Do not open indicator values, such as domains, IP addresses or URLs, in a web browser. Look them up only in Intel explorer.

1. Review the result tabs **(1)** and their counts: **Campaigns**, **Indicators**, **Attack patterns**, **Identities**, **Threat actors**, **Tools**, **Vulnerabilities** and **Reports**. Note whether **Indicators** lists anything for Void Blizzard, or shows a count of 0.

   ![Intel explorer result tabs with their counts for Void Blizzard](./media/lab4-t2s3.png)

1. Select the **Threat actors** tab, and open **Actor Profile: Void Blizzard**. If a **Threat intelligence insights** pane opens on the right, close it. On the **Overview** tab, read the summary **(1)**: it names transportation among the sectors that Void Blizzard targets. Then review **Targeted industries (2)**, which lists the industries tagged on the profile.

   ![Actor Profile Void Blizzard Overview tab with the summary and the targeted industries highlighted](./media/lab4-t2s4.png)

1. Scroll to the **MITRE attack techniques** table and write down two techniques, for example **T1566 - Phishing** and **T1110.003 - Password Spraying**.

   ![MITRE attack techniques table on the Void Blizzard actor profile](./media/lab4-t2s4b.png)

1. Scroll back to the top. In the **Related intelligence** list on the left, select **Activity Profile: Void Blizzard impersonates Microsoft in credential phishing campaign (1)**.

   ![Related intelligence list with the Void Blizzard credential phishing activity profile highlighted](./media/lab4-t2s5a.png)

   The report opens on the **Overview (1)** tab.

   ![Activity Profile report for Void Blizzard on the Overview tab](./media/lab4-t2s5.png)

   > **Note:** If the activity profile is not listed, return to Intel explorer and open it from the **Campaigns** tab.

1. Select the **Analyst report (1)** tab. Read the executive summary **(2)**: the actor runs credential phishing that impersonates Microsoft Teams, and Defender for Endpoint detects its activity with the alert **Void Blizzard Activity**. Write down that alert name.

   ![Void Blizzard report on the Analyst report tab with the executive summary highlighted](./media/lab4-t2s6.png)

1. Select the **Related cases (1)** tab. **No incident cases found** means that no Fabrikam incident case is linked to this actor.

   ![Void Blizzard report on the Related cases tab showing No incident cases found](./media/lab4-t2s7.png)

1. Select the **Impacted assets (1)** tab. **No data available** on every chart means that no Fabrikam device, user or mailbox has an alert tied to this threat.

   ![Void Blizzard report on the Impacted assets tab with No data available on every chart](./media/lab4-t2s8.png)

1. Select the **Endpoints exposure (1)** tab. With the lab VM onboarded, the tab shows the **Exposure level** of Fabrikam's devices to this threat. **No trackable vulnerabilities associated with this threat** means that the threat does not rely on a software vulnerability that a device could have.

   ![Void Blizzard report on the Endpoints exposure tab with the exposure level](./media/lab4-t2s9.png)

   > **Note:** If the tab shows **Unlock Full Threat Analytics**, the Defender for Endpoint Plan 2 data for the lab VM is not available to your account yet. Note it and continue.

1. Select the **Recommended actions (1)** tab. Review the actions and their **Status (2)**, for example **Create Safe Links policies for email messages**. Write down one action as a recommendation for the CISO, and whether Fabrikam has **Completed** it or still has it **To address**.

   ![Void Blizzard report on the Recommended actions tab with the Status column highlighted](./media/lab4-t2s10.png)

   > **Note:** The **Indicators (Preview)** tab lists indicators only for verified tenants and only when Microsoft has published indicators for the threat. If it shows **Complete Verification**, do not submit verification in the lab.

## Task 3: Hunt for Void Blizzard Indicators in Fabrikam's Data

In this task, you will bring Microsoft's threat intelligence indicators into Fabrikam's ISOC workspace and match them against Fabrikam's Azure activity and the lab VM's network connections. An empty result, backed by proof that the data was there, is the negative check the CISO needs.

1. In the Defender portal, select **Content management** > **Content hub**. In the search box **(1)**, enter `Threat Intelligence (NEW)`, press **Enter**, and select the solution **Threat Intelligence (NEW) (2)**.

   ![Content hub with the search box and the Threat Intelligence (NEW) solution highlighted](./media/lab4-t3s1.png)

   > **Note:** If your menu has no **Content management** group, select **Microsoft Sentinel** > **Content management** > **Content hub**, as in Lab 1.

1. In the details pane, select **Install**. In **Select a target**, keep **Microsoft-Sentinel-Workspace (1)** selected.

   ![Select a target pane with Microsoft-Sentinel-Workspace selected](./media/lab4-t3s2.png)

1. Select **Install (1)** at the bottom of the pane. Wait until the solution status shows **Installed**, which takes about a minute.

   ![Install button at the bottom of the Select a target pane](./media/lab4-t3s2b.png)

1. Open the **Data connectors** page as in Lab 1, Task 7. Select the connector **Microsoft Threat Intelligence (1)**. To find it faster, enter `Microsoft Threat Intelligence` in **Search by name or provider**. The list shortens long names, so check the name in the details pane.

   ![Data connectors list with the Microsoft Threat Intelligence connector selected](./media/lab4-t3s3.png)

1. In the details pane, select **Open connector page (1)**.

   ![Microsoft Threat Intelligence details pane with the Open connector page button](./media/lab4-t3s3b.png)

1. Under **Configuration**, keep **All available (1)** in **Import indicators**, and select **Connect (2)**. The status changes to **Connected**. The connector imports indicators of compromise from Microsoft Defender Threat Intelligence into the `ThreatIntelIndicators` table, and the first indicators arrive within a few minutes.

   ![Microsoft Threat Intelligence connector page with Import indicators and the Connect button highlighted](./media/lab4-t3s4.png)

1. Select **Investigation & response (1)** > **Advanced hunting (2)**. If the **Copilot** pane opens on the right, close it. You use it in Task 7.

   ![Defender portal left menu with Investigation & response and Advanced hunting highlighted](./media/lab4-t3s5.png)

1. Paste the following query and select **Run query**. It counts the indicators that the connector imported, by type.

   ```
   ThreatIntelIndicators
   | summarize arg_max(TimeGenerated, *) by Id
   | where IsDeleted == false and IsActive == true
   | summarize Indicators = count() by ObservableKey
   | order by Indicators desc
   ```

   **Expected Output:** One or more rows, such as `network-traffic:src_ref.value` for IP addresses and `file:hashes.'SHA-256'` for file hashes, each with a count. The counts grow while the connector imports.

   ![Advanced hunting results with the ThreatIntelIndicators count by indicator type](./media/lab4-t3s6.png)

   > **Note:** If the query returns no results, the first indicators have not arrived yet. Wait five minutes and select **Run query** again.

1. Select **New query**, paste the following query, and select **Run query**. It takes every active IP address indicator and looks for it as a caller IP address in Fabrikam's Azure activity, and as a remote IP address in the lab VM's network connections, over the last 14 days.

   ```
   let IndicatorIPs = ThreatIntelIndicators
   | summarize arg_max(TimeGenerated, *) by Id
   | where IsDeleted == false and IsActive == true
   | where ObservableKey in ("ipv4-addr:value", "network-traffic:src_ref.value", "network-traffic:dst_ref.value")
   | distinct ObservableValue;
   union
   (AzureActivity
   | where TimeGenerated > ago(14d)
   | where CallerIpAddress in (IndicatorIPs)
   | project TimeGenerated, Source = "AzureActivity", MatchedIP = CallerIpAddress, Detail = OperationNameValue),
   (DeviceNetworkEvents
   | where Timestamp > ago(14d)
   | where RemoteIP in (IndicatorIPs)
   | project TimeGenerated = Timestamp, Source = "DeviceNetworkEvents", MatchedIP = RemoteIP, Detail = DeviceName)
   ```

   **Expected Output:** No results. None of the active IP address indicators from Microsoft threat intelligence appears in Fabrikam's data.

   ![Advanced hunting with the indicator hunt query and no results found](./media/lab4-t3s7.png)

   > **Note:** If a row appears, do not open the IP address. Write down the row and contact CloudLabs support at cloudlabs-support@spektrasystems.com. In a real engagement, this row would start an incident case.

1. Select **New query**, paste the following query, and select **Run query**. It proves that the hunt searched real data, so the empty result in the previous step means something.

   ```
   union
   (AzureActivity
   | where TimeGenerated > ago(14d)
   | summarize Events = count(), DistinctIPs = dcount(CallerIpAddress)
   | extend Source = "AzureActivity"),
   (DeviceNetworkEvents
   | where Timestamp > ago(14d)
   | summarize Events = count(), DistinctIPs = dcount(RemoteIP)
   | extend Source = "DeviceNetworkEvents")
   ```

   **Expected Output:** Two rows, one for each source, with **Events** greater than 0. The Azure activity includes your own changes to the depot network security group in Lab 2 and Lab 3.

   ![Advanced hunting results with the AzureActivity and DeviceNetworkEvents event counts](./media/lab4-t3s8.png)

## Task 4: Check Emerging Threats Against the Lab VM

In this task, you will open a newly published emerging threat and check whether its vulnerability affects the lab VM, Fabrikam's first onboarded device.

1. Select **Threat intelligence** > **Overview**. On the **new emerging threats** card, select a threat that has both the **Emerging** and **CVE** tags **(1)**, for example **Activity Profile: Critical ASP.NET and IIS vulnerabilities**. If no threat has a **CVE** tag, select the first threat.

   ![New emerging threats card with an emerging threat that has the CVE tag highlighted](./media/lab4-t4s1.png)

1. On the **Overview (1)** tab, read how the threat is described, and then select **Related cases (2)** to check whether any Fabrikam incident case is linked to it. **No data available** means that none is.

   ![Emerging threat report with the Overview and Related cases tabs highlighted](./media/lab4-t4s2.png)

1. Select the **Analyst report (1)** tab and write down one CVE ID from the list of vulnerabilities **(2)**, for example `CVE-2026-142748`. Note whether attackers exploited the vulnerability before a patch was available, which makes it a zero-day. If the report lists no CVE ID, write down the threat name and skip the CVE search in the next steps.

   ![Analyst report tab of the emerging threat with the CVE list highlighted](./media/lab4-t4s3.png)

1. Select **Assets (1)** > **Devices (2)**.

   ![Defender portal left menu with Assets and Devices highlighted](./media/lab4-t4s4a.png)

1. In the device list, select the lab VM, **labvm (1)**.

   ![Device inventory with the labvm device highlighted](./media/lab4-t4s4b.png)

1. Close **Introducing Copilot in Defender** if it opens. Select the **Vulnerabilities (1)** tab, enter the CVE ID from step 3 in **Search (2)**, and press **Enter**. Note whether the lab VM is exposed to it **(3)**, its **Severity** and the **Affected Software**.

   ![Lab VM device page on the Vulnerabilities tab with the CVE search and the matching row highlighted](./media/lab4-t4s4.png)

   **Expected Output:** For `CVE-2026-142748`, one row with the severity **Critical** and the affected software **Microsoft .net Framework**. The lab VM is exposed until the .NET Framework security update is installed. Your CVE and result can differ.

   > **Note:** The first vulnerability assessment of a newly onboarded device can take several hours. If the tab shows no data, write down "assessment pending" for the lab VM and continue. The CISO's answer then rests on the hunt in Task 3.

## Task 5: Check Fabrikam's Security Copilot Capacity

In this task, you will check the Security Copilot capacity that you set up in Task 1, see how its usage is measured, so that you can tell the CISO what Copilot costs, and allow a small, capped amount of overage so that the Copilot tasks in this lab are not blocked.

> **Important:** In this task, change only the overage setting that the steps describe. Do not change the number of provisioned units, and do not select **New capacity** or **Switch capacity**. The capacity is billed every hour until you delete it in Task 12.

1. Switch to the Security Copilot tab from Task 1, or open a new browser tab and go to `https://securitycopilot.microsoft.com`. If you are asked to sign in, use the same email and Temporary Access Pass.

   > **Note:** Security Copilot can open in dark mode. To match the pictures in this guide, select the **...** menu next to your name at the bottom left, select **Settings**, and under **Theme**, select **Light**.

1. In the left menu, under **Owner**, select **Owner settings (1)**. Your account has the Global Administrator role, which makes it an owner.

   ![Security Copilot left menu with Owner settings highlighted](./media/lab4-t5s2.png)

1. Under **Azure resource links**, find the **Capacity name (1)**, and under **Security compute units**, find the number of units **(2)**. They show the capacity `FAB-Copilot-<inject key="DeploymentID" enableCopy="false"/>` and **1 unit** that you set up in Task 1.

   ![Owner settings with the capacity name and the number of security compute units highlighted](./media/lab4-t5s3.png)

1. In the left menu, under **Owner**, select **Usage monitoring**. The dashboard opens on the tab of your capacity **(1)**. Review **Provisioned units used (2)** in the last hour and the **Workspace using this capacity (3)**. You use the filter button **(4)** in the next step.

   ![Usage monitoring dashboard with the capacity tab, provisioned units used, the workspace and the filter button highlighted](./media/lab4-t5s4.png)

   > **Note:** The workspace shown here is the Security Copilot workspace `Fabrikam-Copilot-Workspace` from Task 1. It is not the ISOC workspace `Microsoft-Sentinel-Workspace` from Lab 1.

1. Select the filter button. In the **Filters** pane, expand **Category**, select **Agent (1)**, and then select **Apply 1 filter (2)**.

   ![Filters pane with Category expanded, Agent selected and the Apply 1 filter button highlighted](./media/lab4-t5s5a.png)

1. Below the chart, review the sessions that agents ran. The **Category: Agent (1)** filter is shown above the chart, and the table lists the Threat Intelligence Briefing Agent runs from Task 1, with the **Units used (2)** by each run.

   ![Usage monitoring filtered by Category Agent with the Briefing Agent sessions and their units used](./media/lab4-t5s5.png)

   **Expected Output:** One or two sessions of the **Threat Intelligence Briefing Agent (Security Copilot)**, one **Manual** run from **Run agent** and possibly one **Automated** run, each using less than one unit.

   > **Note:** Usage can take several minutes to appear. If the table shows **No usage to show**, the run from Task 1 has not been recorded yet. Check again at the end of Task 11.

1. Select the filter button again, and select **Reset all (1)** to clear the filter. You come back to this dashboard at the end of the lab to see what the whole lab used.

   ![Reset all button at the bottom of the Filters pane](./media/lab4-t5s6.png)

1. Select **Change units (1)**.

   ![Usage monitoring dashboard with the Change units button highlighted](./media/lab4-t5s7.png)

1. In **Security compute units**, keep **1** in **Provisioned security compute units per hour**, and turn on **Use overage units when needed (1)**.

   ![Security compute units dialog with the Use overage units when needed toggle highlighted](./media/lab4-t5s8.png)

1. Under **Number of on-demand units**, select **Set a max-limit**, enter `2` in **units per hour (1)**, and then select **Apply (2)**.

   ![Security compute units dialog with Set a max-limit, 2 units per hour and the Apply button highlighted](./media/lab4-t5s9.png)

   > **Note:** Copilot can now use up to three units in an hour: the provisioned unit and two overage units. Overage units are billed only when they are used. With one unit and no overage, the Copilot tasks later in this lab fail with **Copilot can't respond right now**.

## Task 6: Investigate the Endpoint Incident with Copilot in Defender

In this task, you will investigate the endpoint incident from Lab 1, Task 5 with Security Copilot. Copilot summarizes the incident case, reports the key details of the lab VM, and explains the PowerShell command line, which is the work that takes an analyst the longest on each of Fabrikam's 1,100 monthly alerts.

> **Important:** Do not resolve or classify this incident case or its alerts in this task. In Lab 6, Task 2, the Triage Agent works on the same alert.

1. Return to the Defender portal tab. Select **Cases**, and on the **Incident** tab, open the incident case for the lab VM **(1)** that the detection test raised in Lab 1, Task 5. It has the case name that you wrote down there.

   ![Cases Incident tab with the incident case for the lab VM highlighted](./media/lab4-t6s1.png)

   > **Note:** If the lab VM has no incident case, use the depot NSG incident case from Lab 2 for steps 2 to 4 of this task, and skip steps 5 and 6. The script explanation needs a command line from the lab VM.

1. On the **Overview** page of the case, review the **Summary by Copilot (1)** card, and select **See more** to read all of it.

   **Expected Output:** A summary with the time range of the case, the lab VM `labvm` as the affected device, a short timeline of its alerts, and the processes involved, such as `powershell.exe` and `cmd.exe`.

   ![Case overview with the Summary by Copilot card highlighted](./media/lab4-t6s2.png)

   > **Note:** Copilot output is AI-generated, so the wording and the level of detail vary each time. Check it against the case before you act on it.

1. On the **Summary by Copilot** card, select **See prompts (1)**, and then select **Show key details about device 'labvm' (2)**.

   ![See prompts menu with Show key details about device labvm highlighted](./media/lab4-t6s3.png)

1. The **Case assistant** pane opens on the right. Review the answer **(1)**. It lists the lab VM's exposure, the security controls that are off, and its vulnerable software. The pane also offers **Summarize** and **Generate report** for the whole case.

   ![Case assistant pane with the key details about the lab VM highlighted](./media/lab4-t6s4.png)

1. In the case, select **Artifacts** > **Alerts**, and open the alert **Suspicious process executed PowerShell command**. In the **Process tree**, select the process that ran the detection test command **(1)**. In the details pane, under **Command line**, select the copy icon **(2)** to copy the full command line.

   ![Alert page with the process in the process tree and the command line copy icon highlighted](./media/lab4-t6s5.png)

1. Switch to the Security Copilot tab, start a new session, and enter the following prompt. Paste the command line that you copied in place of `<CommandLine>`, and press **Enter**.

   ```
   Analyze this command line from the lab VM and explain what it does, whether it is malicious, and which MITRE ATT&CK techniques it matches: <CommandLine>
   ```

   **Expected Output:** An explanation that the command starts PowerShell with the execution policy bypassed and a hidden window, uses `System.Net.WebClient` to download `1.exe` from `127.0.0.1` to `C:\test-MDATP-test\invoice.exe` and starts it, with techniques such as **T1059.001: PowerShell** and **T1105: Ingress Tool Transfer**.

   ![Security Copilot response explaining the command line and its MITRE ATT&CK techniques](./media/lab4-t6s6.png)

1. Write down one technique from the response, for example **T1059.001: PowerShell**, and compare it with the techniques that you wrote down for Void Blizzard in Task 2.

## Task 7: Write a Hunting Query in Plain Language

In this task, you will ask Copilot in advanced hunting for a query in plain language and use it to find the attack on Fabrikam's depot network security group from Lab 2, without writing KQL yourself.

1. Select **Investigation & response** > **Advanced hunting**. To open the **Threat hunting assistant**, select **More actions (1)** (the three dots at the top of the page), and then select **Threat hunting assistant (2)**. The assistant opens in a pane on the right.

   ![Advanced hunting More actions menu with Threat hunting assistant highlighted](./media/lab4-t7s1.png)

1. Check the mode badge next to **Threat hunting assistant** at the top of the pane. If it does not show **Query only**, select **More actions (1)** in the pane, point to **Threat hunting assistant mode (2)**, and select **Query only (3)**. In this mode, Copilot writes the KQL query and leaves the analysis to you.

   ![Threat hunting assistant More actions menu with Threat hunting assistant mode and Query only highlighted](./media/lab4-t7s2.png)

1. In **Ask about your data** at the bottom of the pane, enter the following request, and then select **Send (1)**.

   ```
   Show changes to Azure network security group rules in the last 7 days, with who made each change and from which IP address.
   ```

   ![Threat hunting assistant prompt with the request entered and the Send button highlighted](./media/lab4-t7s3.png)

1. Copilot writes the query into the editor, marked `// Authored by Threat Hunting Assistant`, runs it, and summarizes the result in the pane. Select **See the logic behind the query (1)** and read how Copilot built it.

   ![Threat hunting assistant answer with See the logic behind the query highlighted](./media/lab4-t7s4.png)

   **Expected Output:** A query on the `AzureActivity` table that filters on network security group operations, and rows for `FAB-DEPOT-RG-<inject key="DeploymentID" enableCopy="false"/>`: the rule writes from Lab 2 and Lab 3 (`NETWORKSECURITYGROUPS/SECURITYRULES/WRITE`) and the rule deletions, which the portal records as changes to the NSG itself (`NETWORKSECURITYGROUPS/WRITE`), with your account as the **Caller** and your IP address in **CallerIpAddress**.

   ![Advanced hunting results of the Copilot generated query with the caller and IP address columns blurred](./media/lab4-t7s4b.png)

   > **Note:** The generated query and the summary can differ each time. If the query returns no rows or uses another table, ask a follow-up such as `Use the AzureActivity table and include network security group operations`, or compare it with the detection query from Lab 1, Task 8. Select the like or dislike icon to rate the result.

## Task 8: Triage a Reported Phishing Email with the Security Alert Triage Agent

In this task, you will set up the Phishing Triage Agent, report an email as an employee would, and find the agent's verdict. Reported emails are a large share of Fabrikam's alerts that are closed without investigation today.

> **Note:** The agent is also named Security Alert Triage Agent in tenants that are in its preview. The steps are the same.

1. In the Defender portal, select **Setup & configuration (1)** > **Settings (2)** > **Email & collaboration (3)**.

   ![Defender portal left menu with Setup & configuration and Settings highlighted, and the Email & collaboration row in the settings list highlighted](./media/lab4-t8s1.png)

1. Select **Email user reported settings (1)**.

   ![Email & collaboration settings with Email user reported settings highlighted in the list](./media/lab4-t8s1b.png)


1. Check that **Monitor reported messages in Outlook (1)** is selected and that **Use the built-in Report button in Outlook (2)** is selected. Under **Reported message destinations**, check that **Send reported messages to (3)** has a value. If you changed anything, select **Save**.

   ![Email user reported settings with Monitor reported messages in Outlook, the built-in Report button and the reported message destination highlighted](./media/lab4-t8s2.png)

   > **Note:** If **Send reported messages to** has no value, select **Microsoft only**, which needs no reporting mailbox.

1. Select **Email & collaboration** > **Policies & rules** > **Alert policy**. Search for `Email reported by user as malware or phish`, and select the policy **(1)**. Confirm that its **Status (2)** is **On**. If it is off, turn it on. The agent triages the alerts that this policy raises.

   ![Alert policy page with the Email reported by user as malware or phish policy and its status highlighted](./media/lab4-t8s3.png)

1. Select **Setup & configuration** > **Settings** > **Microsoft Defender XDR** > **Permissions and roles (1)**. Under **Workloads**, check that **Email & collaboration security (2)** is **Active**. If it is not, turn it on and select **Activate** in the confirmation message. The agent's email permissions work only on an active workload.

   ![Permissions and roles page with the Email and collaboration workloads highlighted](./media/lab4-t8s5.png)

   > **Note:** Do not change the other toggles.

1. In the left menu, select **Security Copilot**. Under **Ready for setup**, on the **Phishing Triage Agent** card, select **Set up (1)**.

   ![Agents page with the Set up button of the Phishing Triage Agent highlighted](./media/lab4-t8s6a.png)

   > **Note:** If the card is not shown, select **Show more**. If the agent is listed under **Agents in use** already, skip to step 9.

1. Review the agent details, such as the trigger and the required permissions, and then select **Next (1)**. The agent runs automatically when a user reports an email. Setup also disables the alert tuning rule **Auto-Resolve - Email reported by user as malware or phish**, so that reported emails are not closed before the agent sees them.

   ![Phishing Triage Agent details with the Next button highlighted](./media/lab4-t8s7a.png)

1. Wait while setup creates the agent and its own identity in Microsoft Entra ID. Under **Agent role**, select **Create a dedicated role (1)**, and then select **Continue (2)**.

   ![Set up the agent page with Create a dedicated role and the Continue button highlighted](./media/lab4-t8s7.png)

   > **Important:** Setup creates a Microsoft Entra agent identity in the tenant. Do not delete or disable it. Do not select **Pause**, **Remove** or **Edit agent** on the agent page.

1. On **The agent is active**, select **Manage agent (1)** to see the agent page, or close the dialog.

   ![The agent is active page with Manage agent highlighted](./media/lab4-t8s8.png)

1. Open a new browser tab and go to `https://outlook.office.com`. If you are asked to sign in, use the same email and Temporary Access Pass. If **Your privacy matters** appears, select **Continue**. In the **Inbox**, select the **Microsoft Threat Intelligence** email **(1)** that the Threat Intelligence Briefing Agent sent you after Task 1. On the ribbon, select **Report phishing (2)**, the shield icon.

   ![Outlook Inbox with the Microsoft Threat Intelligence email and the Report phishing button highlighted](./media/lab4-t8s10.png)

   > **Note:** Outlook does not let you report a message that you sent to yourself, so this task uses the brief email, which comes from Microsoft. It is not phishing, which is the point: you see how the agent handles a report that turns out to be harmless, the most common case in Fabrikam's queue. If the brief email is not in your Inbox, report any other message that you did not send yourself.

1. In **Report phishing**, select **Report (1)**. Outlook removes the reported message from your Inbox.

   ![Report phishing dialog with the Report button highlighted](./media/lab4-t8s10b.png)

1. Return to the Defender portal tab. Go to `https://security.microsoft.com/reportsubmission?viewid=user`. If a tip or a **Submissions** pane opens, close it. Confirm that the **User reported (1)** tab lists the reported email **(2)** from `MSSecurity-noreply@microsoft.com` with the reason **Phish**. This shows that the report reached Defender.

   ![Submissions page, User reported tab, with the reported email highlighted](./media/lab4-t8s11.png)

1. Select **Investigation & response** > **Incidents & alerts** > **Alerts**, and select **Reset all** to clear the status filter. Look for the alert **Email reported by user as malware or phish (1)** for your mailbox, and open it.

   **Expected Output:** The alert appears 10 to 30 minutes after the report. Because the brief email comes from Microsoft and has no threats, Defender's automated investigation can resolve it as **No threats found** before the agent sees it. Then the alert shows **Resolved**, and **Assigned to** shows **Suppression rule**. If the alert is still open, the **Phishing Triage Agent** triages it: the alert or its incident case shows the agent's classification with the evidence it used, and an **Agent** tag. In that case, the alert page also offers **View agent activity**, which lists the steps the agent took to reach its verdict.

   ![Alerts queue with the Email reported by user as malware or phish alert, investigation state No threats found and status Resolved](./media/lab4-t8s12.png)

   > **Note:** Do not wait for the alert. Continue with Task 9. Task 9, step 4 brings you back to it. The alert is also used in Lab 6, Task 2. If no alert appears by then, contact CloudLabs support at cloudlabs-support@spektrasystems.com.

## Task 9: Act on the Threat Intelligence Brief and Review the Dynamic Threat Detection Agent

In this task, you will read the brief that the Threat Intelligence Briefing Agent wrote for Fabrikam in Task 1, choose one action from it, and check where the Dynamic Threat Detection Agent raises its alerts.

1. In the Defender portal, select **Threat intelligence** > **Overview**. On the **Executive summary by Threat Intelligence Briefing Agent** card, select **View full brief (1)**.

   ![Executive summary by Threat Intelligence Briefing Agent card with the View full brief button highlighted](./media/lab4-t9s1a.png)

   > **Note:** If **View full brief** is still unavailable, the run from Task 1 has not finished. Continue with step 4, and come back to this step after step 5. If the card shows **No access** or the agent was not set up in Task 1, use the recommended action you wrote down in Task 2 instead.

1. A side panel opens with the brief, named **TI Briefing** with the date of the run. Read the **Executive Summary** and **Threats targeting the transportation industry worldwide**, which names the actors that target companies like Fabrikam.

   ![TI Briefing side panel with the executive summary and the threats targeting the transportation industry](./media/lab4-t9s1.png)

1. Scroll down past **Mitigations for Transportation Sector Threats** to **CVEs of Interest Today (1)**. Choose one action, for example enforcing multifactor authentication or patching a listed CVE such as the one you found on the lab VM in Task 4, and write it down for the CISO together with the action from Task 2. Then close the panel.

   ![TI Briefing with the CVEs of Interest Today heading highlighted above the CVE table](./media/lab4-t9s2.png)

1. Select **Investigation & response** > **Incidents & alerts** > **Alerts**. Select **Add filter**, select **Service/detection sources (1)**, and select **Add (2)**.

   ![Alerts Add filter pane with Service/detection sources and the Add button highlighted](./media/lab4-t9s3a.png)

1. Select the new **Service/detection sources: Any** filter and look for **Security Copilot** in the list. Alerts with this source come from the Dynamic Threat Detection Agent, which is in preview, runs on its own, and needs no setup. Close the list without applying it.

   ![Service/detection sources filter list without a Security Copilot entry](./media/lab4-t9s3.png)

   > **Note:** In a new tenant, **Security Copilot** is usually not in the list, because the agent has not found a missed threat yet. That is the expected result. If an alert exists, open it and review the summary, the mapped MITRE ATT&CK techniques and the recommended actions. They are AI-generated, so check them before you act.

1. Return to the reported email incident from Task 8, step 12, and check the **Security Alert Triage Agent** card. If the alert has not appeared yet, note it for Lab 6, Task 2, which tells you what to do.

## Task 10: Turn the Attacker's IP Address into Threat Intelligence

In this task, you will record the IP address that the depot NSG attack came from as a Fabrikam threat indicator, and create an analytics rule that raises an incident whenever that address shows up in Fabrikam's Azure activity again. One confirmed attack then helps catch the attacker's next attempt.

> **Note:** You played the attacker from the lab VM in Lab 2, so in this simulation the attacker's IP address is the lab VM's public IP address. That is what lets you test the new rule with your own activity in this task.

1. In the Defender portal, go to **Investigation & response** > **Advanced hunting**. Select **New query**, paste the following query, and select **Run query (1)**. It finds who added `Allow-RDP-Any` in Lab 2, Task 4, and from which IP address.

   ```
   AzureActivity
   | where TimeGenerated > ago(14d)
   | where OperationNameValue has "SECURITYRULES"
   | where _ResourceId has "Allow-RDP-Any"
   | project TimeGenerated, Caller, CallerIpAddress, OperationNameValue, ActivityStatusValue
   | order by TimeGenerated asc
   ```

   ![Advanced hunting results for the Allow-RDP-Any query with the Caller and CallerIpAddress columns blurred](./media/lab4-t10s1.png)

   **Expected Output:** Rows for the write that added `Allow-RDP-Any`, with your lab account as **Caller** and your IP address in **CallerIpAddress**. The removal in Lab 2, Task 5 is logged on the NSG itself, so it does not match this filter.

   > **Note:** You can also find the address on the depot NSG alert from Lab 2, Task 5: open the alert and look at its **IP** entity. The alert shows the same address.

1. Copy the **CallerIpAddress** value and paste it into Notepad on the lab VM. This is the attacker's IP address in the rest of this task and in Task 11. Also look up the **Case ID** of the `FAB - Inbound rule added to depot NSG` incident case that you wrote down in Lab 2, Task 5. Use the case for `Allow-RDP-Any`, not the newer `Allow-SSH-Any` case from Lab 3, Task 8.

   > **Note:** The lab VM's public IP address can change if the VM was restarted since Lab 2. To check, run `AzureActivity | where TimeGenerated > ago(1h) | summarize arg_max(TimeGenerated, CallerIpAddress) by Caller` and find the row for your account. If its **CallerIpAddress** differs from the Lab 2 address, use the current address as the attacker's IP address in this task: in this simulation, the attacker still works from the lab VM.

   > **Note:** If you no longer have the **Case ID**, go to **Cases** > **Incident** and find the case there.

1. Select **Threat intelligence** > **Intel explorer**. Select the **Indicators (1)** tab, and then select **New (2)**. The **New TI object** pane opens.

   ![Threat intelligence explorer with the Indicators tab and the New button highlighted](./media/lab4-t10s3.png)

   > **Note:** If **New** is not offered, your account does not have the Microsoft Sentinel Contributor role on the ISOC workspace. Contact CloudLabs support at cloudlabs-support@spektrasystems.com, and continue with step 8.

   > **Important:** Create the indicator here, not under **Settings** > **Endpoints** > **Indicators**. Indicators on that page make Defender for Endpoint act on devices, including the lab VM.

1. Set **Object type** to **Indicator**. Under **Pattern**, keep **Pattern builder**, select **New observable (1)**, and select **IPv4 address (2)**. If the attacker's IP address contains colons, it is an IPv6 address: select **IPv6 address** instead.

   ![New observable menu with the IPv4 address and IPv6 address types highlighted](./media/lab4-t10s4a.png)

1. Fill in the following values. The **Pattern** box below the observable shows the pattern that the form builds from them.

   | Setting | Value |
   | --- | --- |
   | **Object type (1)** | **Indicator** |
   | **IPv4 address value (2)** (or **IPv6 address value**) | The attacker's IP address from step 2 |
   | **Name (3)** | `FAB - Attacker IP from depot NSG attack` |
   | **Indicator types (4)** | **Malicious activity** |
   | **Valid until (5)** | Select the calendar and pick a date 30 days from today. The indicator stops matching after this date, so an address that is reassigned later does not raise alerts forever. |

   ![New TI object form with the object type, the IP address value, the name, the indicator type and Valid until highlighted](./media/lab4-t10s4b.png)

1. Scroll down and fill in the remaining values, and then select **Add (4)**. Leave **Source**, **Confidence**, the **Relationship** section and the other fields unchanged.

   - **Description (1):** `Caller IP address of the Allow-RDP-Any change on fab-depot-nsg. Confirmed true positive in Fabrikam incident case <Case ID>. Added by Contoso MSS.` Replace `<Case ID>` with the Case ID from step 2.
   - **Tags (2):** select **Add tag** (**+**), enter `FAB`, and press **Enter**. Then select **Add tag** again, enter `FAB-001`, and press **Enter**.
   - **Traffic light protocol (3):** select **Amber**, which limits sharing to the organizations that need it.

   ![New TI object form with the description, the FAB and FAB-001 tags, Traffic light protocol Amber and the Add button highlighted](./media/lab4-t10s4c.png)

1. In the Intel explorer search box **(1)**, enter `FAB - Attacker IP` and press **Enter**. Select the **Indicators (2)** tab and confirm that your indicator is listed with the source **Microsoft Sentinel** and the tags **FAB** and **FAB-001 (3)**. Do not open the IP address in a web browser.

   ![Intel explorer Indicators tab with the new indicator and its FAB and FAB-001 tags highlighted](./media/lab4-t10s5.png)

   > **Note:** New threat intelligence can take several minutes to appear in Intel explorer search. If it is not listed, continue and search again at the end of this task. The rule in the next steps reads the indicator from the workspace, where it arrives sooner.

1. Now give the indicator something to match. Switch to the Azure portal tab and open `fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/>`. If the Azure portal tab is closed, open `https://portal.azure.com` and search for **Network security groups**. In the left menu, select **Tags**, enter **Name (1)** `FAB-Watch` and **Value (2)** `attacker-ip-test`.

   ![Tags page of the depot NSG with the FAB-Watch name and the attacker-ip-test value highlighted](./media/lab4-t10s6.png)

1. Select **Apply (1)**. This creates a fresh Azure activity event from your IP address without changing any security rule.

   ![Apply button at the bottom of the Tags page](./media/lab4-t10s6b.png)

   > **Note:** A tag change is not a write to a security rule, so the `FAB - Inbound rule added to depot NSG` detection from Lab 1, Task 8 does not fire, and the automation from Lab 2 does not run. In some portal versions the button is named **Save**.

1. Return to the Defender portal. You installed the **Threat Intelligence (NEW)** solution in Task 3, so its rule templates are ready. Select **Investigation & response (1)** > **Detection (2)** > **Analytics (3)**.

   ![Defender portal left menu with Investigation & response, Detection and Analytics highlighted](./media/lab4-t10s8a.png)

1. Select the **Rule templates (1)** tab. In the search box **(2)**, enter `TI map IP entity to AzureActivity` and press **Enter**, and then select the template **TI Map IP Entity to AzureActivity (3)**.

   ![Analytics Rule templates tab with the search box and the TI Map IP Entity to AzureActivity template highlighted](./media/lab4-t10s8b.png)

1. In the details pane, check that the data sources include **Azure Activity (1)**, which you connected in Lab 1, Task 7, and then select **Create rule (2)**.

   ![Template details pane with the Azure Activity data source and the Create rule button highlighted](./media/lab4-t10s8.png)

1. On the **General** step, replace the text in **Name (1)** with `FAB - Attacker IP seen in Azure activity`. Keep the description, the severity **Medium** and the status **Enabled**, and select **Next : Set rule logic > (2)**.

   ![Analytics rule wizard General step with the new name and the Next : Set rule logic button highlighted](./media/lab4-t10s9a.png)

1. Check that the **Rule query (1)** reads the `ThreatIntelIndicators` table, and keep the query, the entity mappings and the template's schedule: the rule runs every hour and compares the indicators from the last 14 days with the Azure activity of the last hour. Select **Next : Incident settings > (2)**.

   ![Set rule logic step with the rule query and the Next : Incident settings button highlighted](./media/lab4-t10s9b.png)

   > **Note:** If the query reads `ThreatIntelligenceIndicator` instead, the template comes from an older solution, and that table no longer receives new indicators. Select **Cancel**, install **Threat Intelligence (NEW)** as in Task 3, and create the rule from its template.

1. Confirm that **Create incidents from alerts triggered by this analytics rule (1)** is **Enabled**, and select **Next : Automated response > (2)**. Add nothing on **Automated response**, and select **Next : Review + create >**.

   ![Incident settings step with incident creation enabled and the Next : Automated response button highlighted](./media/lab4-t10s10a.png)

1. Wait until **Validation passed** appears at the top of the page.

   ![Validation passed message at the top of the analytics rule wizard](./media/lab4-t10s10b.png)

1. Select **Save (1)**.

   ![Save button at the bottom of the Review + create step](./media/lab4-t10s10c.png)

   > **Note:** In some portal versions, the button is named **Create**. The automation rule from Lab 2 runs only on the depot NSG detection, so it does not comment on alerts from this rule.

1. On the **Active rules** tab, confirm that **FAB - Attacker IP seen in Azure activity (1)** is listed with the severity **Medium** and the status **Enabled**.

   ![Analytics Active rules tab with the FAB - Attacker IP seen in Azure activity rule highlighted](./media/lab4-t10s10.png)

   > **Note:** Until you disable this rule in Lab 6, Task 6, any Azure change that you make from the lab VM can raise another Medium `FAB - Attacker IP seen in Azure activity` case. That is expected; leave those cases open.

1. Switch to the Azure portal tab and open the **Tags** page of `fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/>` again. Change the **Value (1)** of `FAB-Watch` to `attacker-ip-test-2`, and select **Apply**. Write down the time. This change falls inside the 1-hour window of the rule's next run, which the change in step 8 may miss.

   ![Tags page of the depot NSG with the FAB-Watch value changed to attacker-ip-test-2](./media/lab4-t10s10d.png)

1. Do not wait for the rule. Check the match yourself right away. Select **Advanced hunting**, select **New query**, paste the following query, replace `<IP address>` with the attacker's IP address, and select **Run query (1)**. It shows your indicator, read from the `ThreatIntelIndicators` table that you filled in Task 3, and the Azure activity from the same address in the last hour.

   ```
   let AttackerIP = "<IP address>";
   union
   (ThreatIntelIndicators
   | where ObservableValue == AttackerIP
   | summarize arg_max(TimeGenerated, *) by Id
   | where IsDeleted == false
   | project TimeGenerated, Source = "Indicator", Detail = strcat(ObservableKey, ", valid until ", tostring(ValidUntil))),
   (AzureActivity
   | where TimeGenerated > ago(1h)
   | where CallerIpAddress == AttackerIP
   | project TimeGenerated, Source = "AzureActivity", Detail = OperationNameValue)
   | order by TimeGenerated desc
   ```

   **Expected Output:** In the **Source** column **(2)**, one row with the source **Indicator** for `ipv4-addr:value` (or `ipv6-addr:value`), and one or more rows with the source **AzureActivity** for the tag changes from steps 8 and 19. This pair is exactly what the new rule looks for.

   ![Advanced hunting with Run query and the Source column showing one Indicator row and AzureActivity rows highlighted](./media/lab4-t10s11.png)

   > **Note:** Do the Azure portal steps of this task in Microsoft Edge on the lab VM, as the lab says. The lab VM has a fixed public IPv4 address. The rule template from Microsoft matches IPv4 addresses only, so an IPv6 address from another computer never raises the case, even when this query shows both rows.

   > **Note:** If there is no **Indicator** row, the indicator has not reached the workspace yet: run the query again in a few minutes. If there is no **AzureActivity** row, the tag change has not arrived yet, which can take up to 20 minutes. In both cases, continue with Task 11 and run the query again at the end of Task 11.

1. The rule runs once when it is saved and then every hour, so its incident can take up to an hour to appear. Continue with Task 11. You check for the incident at the end of Task 11.

## Task 11: Build a Fabrikam Handover Promptbook in Security Copilot

In this task, you will ask Security Copilot the questions that every Contoso MSS analyst answers at a shift handover, save them as a promptbook that takes an incident ID as its input, and run it on a second Fabrikam incident. Every handover then covers the same points, whoever writes it.

> **Important:** Every prompt uses security compute units (SCUs) from the capacity that you created in Task 1. Send each prompt in this task once. If a response says **Copilot can't respond right now** and **Due to your organization's high usage**, the units allowed for the last hour, including the overage limit from Task 5, are used up. Wait a few minutes, and then send the prompt again.

1. In the Defender portal, select **Cases**. On the **Incident (1)** tab, remove the **Priority score** filter as in Lab 2, Task 5. Find these two incidents and write down the number in the **Incident ID (2)** column of each:

   - The depot NSG incident from Lab 2, named after the rule `FAB - Inbound rule added to depot NSG`, with the **Case ID** you wrote down in Lab 2, Task 5 (not the `Allow-SSH-Any` incident from Lab 3, Task 8). Its status is **Closed**, because you closed its case in Lab 2, Task 7.
   - The lab VM incident that you investigated in Task 6.

   ![Cases page with the Incident tab and the Incident ID column highlighted](./media/lab4-t11s1.png)

   > **Note:** Use the **Incident ID** column, not **Case ID**: the two numbers can differ. The depot NSG rule can list more than one incident, because each change to the network security group matches it. Use the row whose **Case ID** you wrote down in Lab 2, Task 5.

1. Switch to the Security Copilot tab from Task 5, or open `https://securitycopilot.microsoft.com` in a new tab. In the left menu, under **History**, select **All history (1)**.

   ![Security Copilot left menu with All history highlighted](./media/lab4-t11s2a.png)

1. On **My sessions**, select **New session (1)**.

   ![My sessions page with the New session button highlighted](./media/lab4-t11s2.png)

   > **Note:** The **Microsoft Defender XDR** plugin is built in, so there is nothing to turn on in **Sources** for this task.

1. Enter the following prompt, replace `<IncidentID>` with the ID of the depot NSG incident, and press **Enter**.

   ```
   Summarize Microsoft Defender XDR incident <IncidentID>. List its entities, including accounts, IP addresses, devices and Azure resources, and the recommended next steps.
   ```

   **Expected Output:** A summary that names the `FAB - Inbound rule added to depot NSG` alert, the `Allow-RDP-Any` rule (Copilot can write it in lower case) added to the depot network security group, your lab account and the IP address that the change came from, with no device. The next steps can be steps such as reviewing the account's sign-ins and confirming that `Allow-RDP-Any` is removed, or a message that no guided response data is available for this incident. Guided responses exist only for some alert types.

   ![Security Copilot response with the incident details and recommended next steps for the depot NSG incident](./media/lab4-t11s4.png)

1. Enter the next prompt, with the same incident ID, and press **Enter**.

   ```
   Write a short handover note for Fabrikam Logistics about incident <IncidentID>. Explain what happened, what was done, and what Fabrikam needs to decide, in plain language for a non-technical reader.
   ```

   **Expected Output:** A short note that a Fabrikam manager can read, with three parts: what happened (an inbound RDP rule was added to a depot network security group), what was done (Contoso MSS removed it) and what Fabrikam needs to decide (whether the change was authorized).

   ![Security Copilot response with the handover note for Fabrikam Logistics](./media/lab4-t11s7.png)

   > **Note:** Copilot output is AI-generated, so the wording and the level of detail vary each time. Check each response against the incident before you share it with Fabrikam. If Copilot answers that it cannot find the incident, check the ID from step 1 and send the prompt again.

1. Scroll to the top of the session. Select the check box at the top **(1)** to select both prompts, and then select the **Create promptbook** icon **(2)** in the toolbar.

   ![Session toolbar with the select all check box and the Create promptbook icon highlighted](./media/lab4-t11s8.png)

   > **Note:** If you sent a prompt again after it failed, clear the check box of the failed copy. Keep one copy of each of the two prompts.

1. In the **Create a promptbook** dialog, enter the following values:

   - **Name (1):** `FAB - Incident handover`
   - **Tags (2):** enter `FAB` and press **Enter**.
   - **Description (3):** `Summarizes a Defender incident with its entities and next steps, and writes a plain handover note for Fabrikam Logistics.`

   ![Create a promptbook dialog with the Name, Tags and Description fields highlighted](./media/lab4-t11s9b.png)

1. Under **Prompts**, point to the first prompt and select **Edit prompt** (the pencil icon). In the edit box **(1)**, replace the incident number with `<IncidentID>`, with angle brackets and no spaces, and then select the check mark at the right of the box. Do the same for the second prompt.

   ![First prompt in edit mode with IncidentID in angle brackets highlighted](./media/lab4-t11s10.png)

1. Check that both prompts now show **IncidentID** as an input **(1)**. Keep **Just me** in **Who can use this promptbook?**, and then select **Create (2)**. **Anyone in my organization** would share the promptbook with every user in Fabrikam's tenant, so Contoso MSS keeps its working promptbooks private here.

   ![Create a promptbook dialog with the two prompts using IncidentID and the Create button highlighted](./media/lab4-t11s11.png)

   > **Note:** If a prompt still shows the number, it has a space inside the brackets or no brackets. Edit that prompt again. The **Create** button has a light colour, but you can select it.

1. On **Promptbook created**, select **View (1)**.

   ![Promptbook created dialog with the View button highlighted](./media/lab4-t11s12.png)

1. On **Promptbooks**, enter `FAB` in the search box **(1)**. On the **FAB - Incident handover** card, select **Get started (2)**.

   ![Promptbooks library filtered on FAB with the FAB - Incident handover card and its Get started button highlighted](./media/lab4-t11s14b.png)

   > **Note:** A new promptbook can take a minute to appear in the library. If it isn't listed, wait a minute and reload the page.

1. In the **IncidentID** box of the first prompt **(1)**, and in the same box of the second prompt, enter the ID of the lab VM incident from step 1. Then select **Submit (2)**. Wait until both prompts have a response.

   ![FAB - Incident handover promptbook with the first IncidentID box and the Submit button highlighted](./media/lab4-t11s16.png)

   **Expected Output:** Two responses about the lab VM incident: a summary with an entities table, such as the lab VM `labvm` and its Azure resource, and a **Recommended Next Steps** section, and then a handover note for Fabrikam.

   ![Promptbook session with the summary and entities of the lab VM incident](./media/lab4-t11s17.png)

   ![Promptbook session with the incident details and the recommended next steps](./media/lab4-t11s17c.png)

   ![Promptbook session with the handover note for Fabrikam Logistics](./media/lab4-t11s17b.png)

   > **Note:** The promptbook only reads the incident. Do not run any action that a response suggests. The **Stop** button can stay red after both responses are shown. If it does, reload the page. If the responses say **Copilot can't respond right now**, the capacity's units for the last hour are used up, as in the Important note at the start of this task. The promptbook is saved, and you can run it again later from **Promptbooks**.

1. Return to the Defender portal, select **Cases**, and then select the **Incident** tab. Remove the **Priority score** filter as in Lab 2, Task 5. Look for an incident case named `FAB - Attacker IP seen in Azure activity` with the severity **Medium (1)**.

   ![Cases Incident tab with the FAB - Attacker IP seen in Azure activity case highlighted](./media/lab4-t11s19.png)

1. If the case is there, open it, select **Artifacts** > **Alerts**, and open the alert. Confirm that the alert names your lab account **(1)**. Under **Related events**, the **Query results (2)** show the match: scroll the row to the right to see the attacker's IP address in **TI_ipEntity** and **CallerIpAddress**, and the Azure operation that it made.

   ![Alert page with the lab account and the Related events query results highlighted](./media/lab4-t11s20.png)

   > **Note:** If there is no case yet, run the query from Task 10, step 20 again. If it shows both the **Indicator** row and an **AzureActivity** row, the match exists and the rule raises it at its next hourly run if the change is less than an hour old. If the last tag change from Task 10 was more than 50 minutes ago, it can fall outside the rule's one-hour window: in the Azure portal, open the **Tags** page of `fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/>`, delete the `FAB-Watch` tag, and select **Apply**, so that the next run has fresh activity to match. Do not wait. Look for the case when you open **Cases** > **Incident** in Lab 6, Task 3.

1. Return to the Security Copilot tab. In the left menu, under **Owner**, select **Usage monitoring (1)**. Review **Provisioned units used (2)** and the chart of units used per hour. Then scroll down to the list of sessions, which shows the units that each session, agent and promptbook used in this lab. This is the cost side of the answer for the CISO.

   ![Usage monitoring page with the Usage monitoring menu item and Provisioned units used highlighted](./media/lab4-t11s18.png)

## Task 12: Delete the Security Copilot Capacity

In this task, you will delete the Security Copilot capacity that you created in Task 1. The capacity is billed for every hour that it exists, and the remaining labs don't use it.

1. In a new browser tab, go to `https://portal.azure.com`. Search for and select **Resource groups**, and then select **ODL-MSPISOC-<inject key="DeploymentID" enableCopy="false"/> (1)**.

   ![Resource groups list with the ODL-MSPISOC resource group highlighted](./media/lab4-t12s1.png)

1. Select **FAB-Copilot-<inject key="DeploymentID" enableCopy="false"/> (1)**, of the type **Microsoft Security compute capacity**.

   ![Resources tab of the resource group with the FAB-Copilot capacity highlighted](./media/lab4-t12s2.png)

1. On the capacity's **Overview** page, select **Delete (1)**.

   ![FAB-Copilot capacity overview page with the Delete button highlighted](./media/lab4-t12s3.png)

1. In **Delete resource**, select **Yes (1)**.

   ![Delete resource confirmation with the Yes button highlighted](./media/lab4-t12s4.png)

1. Return to the resource group, and select **Refresh (1)** after a minute.

   **Expected Output:** `FAB-Copilot-<inject key="DeploymentID" enableCopy="false"/>` is no longer in the list of resources.

   ![Resources tab of the resource group without the FAB-Copilot capacity](./media/lab4-t12s5.png)

   > **Note:** If the capacity is still listed after five minutes, select it and delete it again. If it still can't be deleted, contact CloudLabs support at cloudlabs-support@spektrasystems.com.

## Review

In this lab, you completed the following:

- Reviewed the threats Microsoft ranks for Fabrikam and set up the Threat Intelligence Briefing Agent for the transportation industry.
- Profiled Void Blizzard in Intel explorer and read its threat analytics report against Fabrikam's assets.
- Hunted for Microsoft's IP indicators in Fabrikam's Azure activity and the lab VM's network connections, and proved that the data was searched.
- Checked an emerging threat and its CVE against the lab VM.
- Checked Fabrikam's Security Copilot capacity and filtered its usage by agent sessions.
- Investigated the endpoint incident with an incident summary, guided responses and script analysis from Copilot.
- Generated a hunting query in plain language that found the depot network security group attack from Lab 2.
- Set up the Security Alert Triage Agent, reported a test phishing email, and found the agent's verdict.
- Chose an action from the threat intelligence brief and checked where Dynamic Threat Detection Agent alerts appear.
- Turned the attacker's IP address from the depot NSG attack into a tagged Fabrikam threat indicator with an expiry date, and created the `FAB - Attacker IP seen in Azure activity` rule from the TI map template to watch for it.
- Built the `FAB - Incident handover` promptbook from a Security Copilot session, ran it on a second incident, and reviewed what the lab's Copilot work cost.
- Deleted the Security Copilot capacity so that it stops billing.

You can now tell the Fabrikam CISO that Fabrikam shows no sign of Void Blizzard in its Azure activity or on its onboarded device, which actions reduce its exposure, that the address behind the depot attack is now watched in Fabrikam's Azure activity, and that Security Copilot, its agents and a reusable handover promptbook summarize, analyze and triage alerts for three analysts at a cost you can see per session.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![Next button](./media/502.png)

## You have successfully completed the lab
