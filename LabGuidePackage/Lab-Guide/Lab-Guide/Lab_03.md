# Lab 3 - Tune detections and respond on the endpoint

### Estimated Duration: 65 Minutes

## Overview

> **Scenario:** "Our network team makes approved changes to the depot network every week. Stop paging us for those, but catch everything else, and act on our devices faster." - IT manager, Fabrikam Logistics

The depot NSG detection from Lab 1, Task 8 works, but it fires on every inbound rule, including the changes Fabrikam's network team approves in advance. In this lab, you review what SOC optimization recommends for Fabrikam's workspace, load Fabrikam's approved changes into a watchlist, and tune the detection so that it ignores approved rules and raises one alert for every other change. You prove the tuning with one approved and one unapproved rule. You then extend detection to the lab VM: a custom detection rule catches a reconnaissance command and starts an antivirus scan on its own, and you open a live response session to collect evidence from the device. In Lab 4, you hunt for the threat actor behind the news and investigate with Security Copilot.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Review SOC optimization recommendations
- Task 2: Create the approved changes watchlist
- Task 3: Tune the depot NSG detection with the watchlist
- Task 4: Test the tuning with an approved and an unapproved change
- Task 5: Create a custom detection rule with an automated response
- Task 6: Trigger the custom detection and check the response
- Task 7: Collect evidence with live response
- Task 8: Verify the tuning and close the test cases

## Task 1: Review SOC Optimization Recommendations

In this task, you will check what SOC optimization recommends for Fabrikam's workspace, which is where Contoso MSS looks first for coverage gaps and data that adds no security value.

1. In Microsoft Edge on the lab VM, go to `https://security.microsoft.com`. If you are asked to sign in, sign in the same way as in Lab 1, Task 1, with the following credentials:

   - **Email:** <inject key="AzureAdUserEmail" enableCopy="true"/>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword" enableCopy="true"/>

1. In the left menu, select **SOC optimization (1)**.

   ![Defender portal left menu with SOC optimization highlighted](./media/lab3-t1s2.png)

1. Under **Your optimization data**, review **Data ingested (1)**, **Threat-based coverage optimizations (2)** and **Optimization status (3)**. **Threat-based coverage optimizations** compares the analytics rules in Fabrikam's workspace, such as the depot NSG detection, with the detections that Microsoft recommends for each threat.

   ![SOC optimization page with the Data ingested, Threat-based coverage optimizations and Optimization status sections highlighted](./media/lab3-t1s3.png)

1. Below the summary, select the **Recommendation type (1)** filter.

   ![SOC optimization filters with the Recommendation type filter highlighted](./media/lab3-t1s4.png)

1. Review the types that are offered, for example **SIEM setup**, **Cost optimization** and **Coverage improvement**, and then select **Cancel (1)**.

   ![Recommendation type filter list with Security posture, Lower Defender data costs, SIEM setup, Cost optimization and Coverage improvement](./media/lab3-t1s4b.png)

1. Scroll to the recommendation cards. On a card under **SIEM setup** or **Coverage improvement**, select **View details (1)**, and read why it is recommended.

   ![SIEM setup recommendation cards with the View details button of the first card highlighted](./media/lab3-t1s5.png)

   > **Note:** SOC optimization calculates recommendations every 24 hours, so a new workspace can show none yet. If no cards are listed, that is expected for the workspace you created in Lab 1. Continue with Task 2. You check the page again in Task 8, Step 14.

1. In the details pane, select **Change status (1)** > **Mark as in progress (2)**. Mark as in progress tells the rest of the Contoso MSS team that someone is working on it.

   ![Recommendation details pane with Change status open and Mark as in progress highlighted](./media/lab3-t1s5b.png)

1. Close the details pane and confirm that the card now shows **In progress (1)**.

   ![Recommendation card with the In progress status highlighted](./media/lab3-t1s5c.png)

## Task 2: Create the Approved Changes Watchlist

In this task, you will turn the list of firewall changes that Fabrikam's network team has approved into a watchlist, so that detections can look up an approved rule name instead of paging Contoso MSS.

1. On the lab VM, in the search box on the taskbar, type `Notepad`, and then select **Notepad (1)**.

   ![Windows taskbar search results with the Notepad app highlighted](./media/lab3-t2s1.png)

1. Paste the following text. The first line holds the column names, and each other line is one approved inbound rule with its change ticket.

   ```
   RuleName,ChangeTicket,ApprovedBy
   Allow-HTTPS-Depot,CHG-2041,Fabrikam IT manager
   Allow-VPN-Depot,CHG-2042,Fabrikam IT manager
   ```

1. Select **File** > **Save As**. Make sure that the dialog shows the **Documents (1)** folder, set **Save as type** to **All Files** and **File name** to `FAB-Approved-Changes.csv` **(2)**, and then select **Save (3)**. Keep Notepad open.

   ![Notepad Save As dialog with the Documents folder, All Files as the type, FAB-Approved-Changes.csv as the file name and the Save button](./media/lab3-t2s3.png)

   > **Note:** If **Save as type** is not shown, enter the file name in quotation marks, `"FAB-Approved-Changes.csv"`, so that Notepad does not add `.txt`.

1. In the Defender portal, select **Microsoft Sentinel (1)** > **Configuration (2)** > **Watchlist (3)**.

   ![Defender portal left menu with Microsoft Sentinel, Configuration and Watchlist highlighted](./media/lab3-t2s4.png)

1. On the **My Watchlists** tab, select **+ New (1)**. The **Watchlist wizard** opens on the **General** page.

   ![Watchlists page with the New button highlighted](./media/lab3-t2s5.png)

1. Enter the following values **(1)**:

   | Field | Value |
   | --- | --- |
   | **Name** | `FAB-Approved-Changes` |
   | **Description** | `Inbound NSG rules approved by Fabrikam's network team` |
   | **Alias** | `FAB-Approved-Changes` |

   Queries find a watchlist by its alias, so the alias must match exactly.

   ![Watchlist wizard General page with the name, description and alias filled in](./media/lab3-t2s6.png)

1. Select **Next : Source > (1)**.

   ![Next : Source button at the bottom of the watchlist wizard](./media/lab3-t2s6b.png)

1. On the **Source** page, keep **Source type** **Local file**, **File type** **CSV file with a header (.csv)** and **Number of lines before row with headings** `0`. Select **Browse for files (1)**. In the **Open** dialog, go to **Documents**, select `FAB-Approved-Changes.csv`, and then select **Open**.

   ![Watchlist wizard Source page with the Browse for files button highlighted](./media/lab3-t2s7c.png)

1. In **SearchKey (1)**, select **RuleName**. The **File preview** shows the two approved rules.

   ![Watchlist wizard Source page with RuleName as the SearchKey and the preview of two rows](./media/lab3-t2s8.png)

1. Select **Next : Review + create > (1)**.

   ![Next : Review + create button at the bottom of the watchlist wizard](./media/lab3-t2s8b.png)

1. On the **Review + create** page, review the values.

   ![Watchlist wizard Review + create page with the values](./media/lab3-t2s9.png)

   Select **Create (1)**.

   ![Create button at the bottom of the watchlist wizard](./media/lab3-t2s9d.png)

1. Select **Refresh (1)** until **FAB-Approved-Changes (2)** appears in the list.

   ![Watchlists page with the Refresh button and FAB-Approved-Changes in the list](./media/lab3-t2s9b.png)

1. Go to **Investigation & response** > **Hunting** > **Advanced hunting**, paste the following query in a new query tab, and select **Run query (1)**:

   ```
   _GetWatchlist('FAB-Approved-Changes')
   | project RuleName, ChangeTicket, ApprovedBy, SearchKey
   ```

   **Expected Output:** Two rows **(2)**, `Allow-HTTPS-Depot` and `Allow-VPN-Depot`, with their change tickets. **SearchKey** repeats the rule name.

   ![Advanced hunting results for the _GetWatchlist query showing the two approved rules and the SearchKey column](./media/lab3-t2s10.png)

   > **Note:** A new watchlist can take up to an hour to become available in Advanced hunting. Until then, the query returns an error that `RuleName` cannot be resolved. Continue with Task 3, and run this query again in Task 3, Step 15, before you save the rule.

## Task 3: Tune the Depot NSG Detection with the Watchlist

In this task, you will change the depot NSG detection so that it skips rules on Fabrikam's approved list, and so that every other change raises exactly one alert, even when two changes happen within an hour.

1. In the Defender portal, select **Microsoft Sentinel (1)** > **Configuration (2)** > **Analytics (3)**.

   ![Defender portal left menu with Microsoft Sentinel, Configuration and Analytics highlighted](./media/lab3-t3s1.png)

1. On the **Active rules** tab, select **FAB - Inbound rule added to depot NSG (1)**. In the details pane, select **Edit (2)**. The analytics rule wizard opens on the **General** step.

   ![Analytics page with the FAB - Inbound rule added to depot NSG rule selected and the Edit button in the details pane](./media/lab3-t3s2.png)

1. Keep the name, severity and MITRE ATT&CK values. Replace the text in **Description (1)** with the following value, and then select **Next : Set rule logic > (2)**.

   ```
   Detects a successful create or update of a security rule on a Fabrikam depot network security group, unless the rule name is on the FAB-Approved-Changes watchlist.
   ```

   ![Analytics rule wizard General step with the new description and the Next : Set rule logic button](./media/lab3-t3s3.png)

1. In **Rule query**, delete the existing query and paste the following query:

   ```
   let ApprovedRules = _GetWatchlist('FAB-Approved-Changes')
       | project ApprovedRule = tolower(tostring(RuleName));
   AzureActivity
   | where OperationNameValue =~ "MICROSOFT.NETWORK/NETWORKSECURITYGROUPS/SECURITYRULES/WRITE"
   | where ActivityStatusValue in~ ("Success", "Succeeded")
   | where _ResourceId has "fab-depot-nsg"
   | where ingestion_time() > ago(5m)
   | extend RuleName = tolower(tostring(split(_ResourceId, "/")[-1]))
   | where RuleName !in (ApprovedRules)
   | project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, _ResourceId, OperationNameValue, RuleName
   ```

1. Review what changed compared with Lab 1, Task 8:

   - The `let` statement reads the rule names from the watchlist.
   - `split(_ResourceId, "/")[-1]` takes the last part of the resource ID, which is the name of the security rule, for example `allow-https-depot`.
   - `tolower` on both sides makes the comparison ignore letter case, because Azure can store the resource ID in lowercase while the watchlist uses mixed case.
   - `ingestion_time() > ago(5m)` keeps only events that reached the workspace since the last run, 5 minutes ago. Each change then raises one alert, even though the rule still looks back 1 hour.

1. Confirm that **Rule query (1)** shows the new query, and then select **View query results (2)**.

   ![Set rule logic step with the tuned rule query and the View query results link](./media/lab3-t3s5.png)

1. In the **Advanced hunting** panel that opens with your query, select **Run query (1)**. Expect no results, because no inbound rule was added to the depot NSG in the last 5 minutes.

   ![Advanced hunting panel from the analytics rule wizard with the Run query button and no results](./media/lab3-t3s6.png)

1. Select **Cancel (1)** at the bottom of the panel to return to the wizard.

   ![Cancel button at the bottom of the Advanced hunting panel](./media/lab3-t3s6b.png)

   > **Note:** If the results in Step 7 show an error that `RuleName` cannot be resolved, the watchlist is not available in queries yet, which can take up to an hour. Continue with Steps 9 to 14. Any other error means the query was not pasted exactly.

1. Expand **Entity mapping (1)**. Confirm that the three mappings **(2)** from Lab 1, Task 8 are still there: **Account** with **FullName** and **Caller**, **IP** with **Address** and **CallerIpAddress**, and **Azure Resource** with **ResourceId** and **_ResourceId**. Add any mapping that is missing.

   ![Entity mapping expanded with the Account, IP and Azure Resource mappings](./media/lab3-t3s7.png)

1. Scroll to **Query scheduling**. Confirm that **Run query every (1)** is `5` **Minutes** and **Lookup data from the last (2)** is `1` **Hours**.

1. Under **Suppression**, turn **Stop running query after alert is generated (3)** to **Off**. In Lab 1, suppression stopped the rule for an hour after each alert, so a second unapproved change in that hour raised no alert. The `ingestion_time()` filter now prevents repeat alerts instead, so suppression would only hide real changes.

   ![Query scheduling with 5 minutes and 1 hour, and Suppression turned Off](./media/lab3-t3s9.png)

1. Select **Next : Incident settings > (1)**.

   ![Next : Incident settings button at the bottom of the analytics rule wizard](./media/lab3-t3s10.png)

1. Keep the settings, and select **Next : Automated response > (1)**.

   ![Next : Automated response button at the bottom of the Incident settings step](./media/lab3-t3s10b.png)

1. Keep the settings, and select **Next : Review + create > (1)**. The automation rule from Lab 2, Task 4 still runs the playbook for this rule, because the rule name has not changed.

   ![Next : Review + create button at the bottom of the Automated response step](./media/lab3-t3s10c.png)

1. If the `_GetWatchlist` query in Task 2, Step 13 returned an error, run it again now in a new browser tab, and keep the wizard open in this tab. If it returns the two rows, continue. If it still returns an error, select **Cancel** in the wizard without saving, continue with Tasks 5 to 7, which do not depend on this rule, and then repeat this task and Task 4. When the query works, wait until **Validation passed (1)** appears at the top of the page.

   ![Validation passed message at the top of the analytics rule wizard](./media/lab3-t3s11a.png)

1. Select **Save (1)**.

   ![Save button at the bottom of the Review + create step](./media/lab3-t3s11b.png)

   > **Note:** In some portal versions, the button is named **Create**. If validation fails, select the step marked with a red icon, correct the value, and return to **Review + create**.

1. On the **Active rules** tab, confirm that **FAB - Inbound rule added to depot NSG** still shows the severity **High (1)** and the status **Enabled (2)**. Select the rule and check that the details pane shows the new description **(3)**.

   ![Analytics page with the FAB rule at High severity and Enabled, and the details pane with the new description](./media/lab3-t3s12.png)

## Task 4: Test the Tuning with an Approved and an Unapproved Change

In this task, you will act as Fabrikam's network team and make the approved change `Allow-HTTPS-Depot`, and then act as an attacker and add the unapproved rule `Allow-SSH-Any`. The NSG is still attached to nothing, so neither rule exposes anything.

1. Switch to the Azure portal tab, or open a new tab and go to `https://portal.azure.com`. If you are asked to sign in, sign in the same way as in Lab 1, Task 1.

1. Open the **Network security groups** list as in Lab 2, Task 4, Step 11, and select **fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/> (1)**.

   ![Network security groups list with the fab-depot-nsg network security group highlighted](./media/lab3-t4s2.png)

1. In the left menu, under **Settings**, select **Inbound security rules (1)**.

   ![Network security group left menu with Inbound security rules highlighted](./media/lab3-t4s3.png)

1. Select **+ Add (1)**. The **Add inbound security rule** pane opens.

   ![Inbound security rules toolbar with the Add button highlighted](./media/lab3-t4s3b.png)

1. Enter the following values for the approved change. Leave every other value unchanged, and then select **Add (6)**.

   | Setting | Value |
   | --- | --- |
   | **Source (1)** | **IP Addresses** |
   | **Source IP addresses/CIDR ranges (2)** | `10.20.0.0/16` |
   | **Source port ranges** | `*` |
   | **Destination** | **Any** |
   | **Service (3)** | **HTTPS** (this fills in **Destination port ranges** `443` and **Protocol** **TCP**) |
   | **Action** | **Allow** |
   | **Priority (4)** | `110` |
   | **Name (5)** | `Allow-HTTPS-Depot` |

   The source is a private address range, as a depot network would be, so this rule is narrow. Its name is on the watchlist.

   ![Add inbound security rule pane with IP Addresses as the source, 10.20.0.0/16, HTTPS, priority 110, the name Allow-HTTPS-Depot and the Add button](./media/lab3-t4s4.png)

1. When **Allow-HTTPS-Depot** appears in the list, select **+ Add** again and enter the following values for the unapproved change. Leave every other value unchanged, and then select **Add (3)**. **Priority** is filled in as `120`.

   | Setting | Value |
   | --- | --- |
   | **Source** | **Any** |
   | **Source port ranges** | `*` |
   | **Destination** | **Any** |
   | **Service (1)** | **SSH** (this fills in **Destination port ranges** `22` and **Protocol** **TCP**) |
   | **Action** | **Allow** |
   | **Priority** | `120` |
   | **Name (2)** | `Allow-SSH-Any` |

   ![Add inbound security rule pane with SSH as the service, the name Allow-SSH-Any and the Add button](./media/lab3-t4s5.png)

   > **Note:** If the pane warns that SSH port 22 is exposed to the internet, that is expected: an attacker would ignore it, and in this lab the NSG is attached to nothing.

1. Confirm that **Allow-HTTPS-Depot** and **Allow-SSH-Any** are listed above the default rules with the priorities **110** and **120**. Write down the time.

   ![Inbound security rules list with Allow-HTTPS-Depot at priority 110 and Allow-SSH-Any at priority 120 above the default rules](./media/lab3-t4s6.png)

   > **Note:** The expected result is one new alert, for `Allow-SSH-Any` only, which the automation from Lab 2 enriches. Azure Activity and the 5-minute rule need about 10 to 20 minutes, so do not wait. Keep this Azure portal tab open, continue with Task 5, and check the result in Task 8, Step 1. If you already did Tasks 5 to 7, continue with Task 8.

## Task 5: Create a Custom Detection Rule with an Automated Response

In this task, you will create a Microsoft Defender XDR custom detection rule that watches the lab VM for a reconnaissance command and runs an antivirus scan on the device as soon as it matches. You use a harmless command with a unique marker, `FAB-RECON-TEST`, so that only your test matches.

1. On the lab VM, select **Start**, type `cmd`, and select **Command Prompt (1)** to open it.

   ![Start menu search for cmd with the Command Prompt app highlighted](./media/lab3-t5s1.png)

1. Run the following command. It prints the marker and then runs `whoami /all`, which lists the signed-in account, its groups and its privileges, the way an attacker checks what a stolen account can do. It changes nothing on the lab VM.

   ```
   cmd.exe /c "echo FAB-RECON-TEST && whoami /all"
   ```

1. Confirm that the window shows `FAB-RECON-TEST` **(1)** followed by the **USER INFORMATION**, **GROUP INFORMATION** and **PRIVILEGES INFORMATION** sections. The output is long, so scroll up in the window to see the start of it. Keep the Command Prompt window open.

   ![Command Prompt window showing the command, FAB-RECON-TEST and the start of the whoami output](./media/lab3-t5s2.png)

1. In the Defender portal, go to **Investigation & response** > **Advanced hunting**, paste the following query in a new query tab, and select **Run query (1)**. It finds the process that ran your marked command and returns the columns a custom detection needs: **Timestamp**, **DeviceId** and **ReportId**.

   ```
   DeviceProcessEvents
   | where ProcessCommandLine has "FAB-RECON-TEST"
   | where ProcessCommandLine has "whoami"
   | project Timestamp, DeviceId, DeviceName, ReportId, AccountName, FileName, ProcessCommandLine
   ```

   **Expected Output:** At least one row **(2)** for the lab VM, **labvm**. Scroll the results to the right to see **FileName** `cmd.exe` and the command line from Step 1.

   ![Advanced hunting results for the FAB-RECON-TEST query with the Run query button and the labvm row highlighted](./media/lab3-t5s3.png)

   > **Note:** Device events can take a few minutes to reach advanced hunting. If the query returns no results, wait two minutes and select **Run query** again. The query has no comment lines, joins or unions, and it reads one table, which lets the rule run in near real time.

1. Above the query editor, select **Create detection rule (1)**. The **Custom detection** wizard opens on the **General** step. If an **Introducing unified custom detections** banner is shown, close it.

   ![Create detection rule button above the query editor](./media/lab3-t5s4.png)

1. On the **General** step, enter the following values. **Frequency (3)** is already set to **Continuous (NRT)**, which checks events as they arrive instead of on a schedule.

   | Field | Value |
   | --- | --- |
   | **Detection name (1)** | `FAB - Recon test command on a device` |
   | **Rule Description (2)** | `Detects the Contoso MSS reconnaissance test command marked FAB-RECON-TEST on a Fabrikam device.` |

   ![General step with the detection name, the rule description and Continuous (NRT) frequency highlighted](./media/lab3-t5s5.png)

1. Scroll down and set the remaining values, and then select **Next (4)**:

   - **Severity (1):** **Medium**, which keeps this test apart from the High severity depot NSG alerts.
   - **MITRE ATT&CK (2):** in the search box, enter `T1033`, and select **T1033 - System Owner/User Discovery** under **Discovery**.
   - **Recommended actions (3):** `Check the antivirus scan result in the Action center and open a live response session on the device.`

   ![General step with Medium severity, the T1033 technique, the recommended actions and the Next button highlighted](./media/lab3-t5s5b.png)

   > **Note:** If **Continuous (NRT)** is not offered, select **Every hour**. The alert in Task 6 then takes up to an hour to appear.

1. On the **Alert settings** step, replace the text in **Alert title (1)** with `FAB - Recon test command on a device`, and the text in **Description (2)** with `Contoso MSS recon test command FAB-RECON-TEST ran on {{DeviceName}}.` Under **Entity mapping**, confirm that **Impacted Assets (3)** lists the entity **Device** with the identifier **DeviceId** mapped to the column **DeviceId**. Select **Next (4)**.

   ![Alert settings step with the alert title, the description, the Device entity mapping and the Next button highlighted](./media/lab3-t5s6.png)

   > **Note:** `{{DeviceName}}` inserts the device name from the query results into the alert description.

1. On the **Incident settings** step, keep **Include in correlation**, leave **Group related alerts, triggered by this custom detection rule, into incidents (1)** turned off, and select **Next (2)**.

   ![Incident settings step with alert grouping turned off and the Next button highlighted](./media/lab3-t5s7.png)

1. On the **Automated actions** step, under **Remediation actions to take**, expand **Devices** and select **Run antivirus scan (1)** only. Leave every other action cleared, and leave **Shielding** and **Attack disruption** under **Protection actions to take** turned **Off**. Select **Next (2)**.

   ![Automated actions step with Devices expanded, Run antivirus scan selected and the Next button highlighted](./media/lab3-t5s8.png)

   > **Important:** Never select **Isolate device** or **Restrict app execution**, and never turn on **Shielding** or **Attack disruption** here. You are working inside the lab VM, and these actions would cut you off from it.

1. On the **Review and create** step, check the values, and then select **Submit (1)**. The rule starts running right away, and the advanced hunting tab is renamed after the rule.

   ![Submit button at the bottom of the Review and create step](./media/lab3-t5s10.png)

1. Go to **Investigation & response** > **Detection** > **Custom detection rules**. If a **New rules management experience** banner is shown, select **Close**. Confirm that **FAB - Recon test command on a device (1)** is listed with the rule type **Custom detection rule** and the scheduling type **NRT**.

   ![Custom detection rules list with the FAB - Recon test command on a device rule highlighted](./media/lab3-t5s11.png)

## Task 6: Trigger the Custom Detection and Check the Response

In this task, you will run the marked command again and confirm that, without an analyst, Defender raised an alert, opened an incident case and started an antivirus scan on the lab VM.

1. In the Command Prompt window on the lab VM, run the command from Task 5, Step 1 again, and write down the time:

   ```
   cmd.exe /c "echo FAB-RECON-TEST && whoami /all"
   ```

1. In the Defender portal, select **Cases**, and then select the **Incident (1)** tab. If the list shows **No incident cases found**, remove the **Priority score** filter.

   ![Cases page with the Incident tab highlighted](./media/lab3-t6s2.png)

1. Select **Refresh (1)** until an incident case **(2)** with the severity **Medium** appears for the lab VM. Defender names the case after what it found, for example **Discovery incident on one endpoint**. Write down its **Case ID** from the **Case ID** column, and then open the case. You close this case in Task 8.

   ![Cases Incident tab with the Refresh button and the new Medium incident case for the lab VM highlighted](./media/lab3-t6s3.png)

   > **Note:** With **Continuous (NRT)**, the alert usually appears within a few minutes. The rule also checks recent data when you create it, so an alert for the run in Task 5 can appear first, and both runs can end up in one alert or in two. Either is fine. Defender can also add its own alert about the `whoami` command to the same case. If nothing appears after 10 minutes, continue with Task 7 and check again in Task 8, Step 9.

1. In the case, under **Artifacts**, select **Alerts (1)**, and open the **FAB - Recon test command on a device (2)** alert. The case can also hold other alerts for the lab VM.

   ![Case Alerts list with the FAB - Recon test command on a device alert highlighted](./media/lab3-t6s4a.png)

1. On the alert page, confirm that the alert shows the lab VM **(1)** as the device, and the description **(2)** with the `FAB-RECON-TEST` marker. Under **Actions taken**, the rule already started **Run antivirus scan (3)** on the device, with no analyst involved.

   ![Alert page with the lab VM, the alert description and the Run antivirus scan action highlighted](./media/lab3-t6s4.png)

1. Go to **Investigation & response** > **Actions & submissions** > **Action center**, and select the **History (1)** tab.

   > **Note:** In some portal versions, **Action center** is under **Actions and submissions** at the top level of the menu.

1. On the **History** tab, find the **Start antivirus scan (2)** action for the lab VM. Confirm that it started after you created the rule in Task 5, Step 10. A new rule checks past data when it is saved, so the first scan can start before you run the test command.

   ![Action center History tab with the Start antivirus scan action highlighted](./media/lab3-t6s6.png)

1. Scroll the list to the right. In the same row, confirm that **Action source** is **Custom detection action (1)**, and check its **Status**, for example **Pending**, **In progress** or **Completed**. A second scan request while one is running can show **Failed** or be skipped; that is expected.

   ![Action center History tab scrolled right, with Action source Custom detection action and Status Completed highlighted for the scan](./media/lab3-t6s6b.png)

   > **Note:** The action is a full Microsoft Defender Antivirus scan, so it can run for a long time and the lab VM can be slightly slower meanwhile. Defender limits the scan's CPU load. You do not need to wait for it to finish. If the action is not listed yet, refresh after a minute.

1. Go to **Investigation & response** > **Detection** > **Custom detection rules**, and select **FAB - Recon test command on a device**. Check **Triggered alerts (1)** and **Triggered actions (2)**, and **Applied Actions (3)** in the **Entity Summary**. They list what the rule did on its own: the alert, and the antivirus scan on the lab VM.

   ![Custom detection rule page with the Triggered alerts and Triggered actions tabs and Applied Actions highlighted](./media/lab3-t6s7.png)

## Task 7: Collect Evidence with Live Response

In this task, you will open a live response session on the lab VM, the remote shell that Contoso MSS analysts use to look at a Fabrikam device and collect a file without asking Fabrikam's IT team for access.

1. Create a small file to collect as evidence. On the lab VM, select **Start**, type `notepad`, and open **Notepad**. In the empty document, enter the following text:

   ```
   Fabrikam live response test file
   ```

   ![Notepad window with the text Fabrikam live response test file](./media/lab3-t7s1.png)

1. Select **File (1)** > **Save As (2)**.

   ![Notepad File menu open with Save As highlighted](./media/lab3-t7s2.png)

1. In **File name (1)**, enter the following path, keep **Save as type** set to **Text Documents (\*.txt)**, and select **Save (2)**. Then close Notepad.

   ```
   C:\Users\Public\Documents\FAB-LR-Evidence.txt
   ```

   ![Save As dialog with the file name path and the Save button highlighted](./media/lab3-t7s2b.png)

1. In the Defender portal, go to **Setup & configuration** > **Settings** > **Endpoints**. Under **General**, select **Optional features (1)**. In some portal versions, the page is named **Advanced features**.

1. Turn on **Live Response (2)**. The lab VM runs Windows Server, so also turn on **Live Response for Servers (3)**. Leave **Live Response unsigned script execution** turned off. Select **Save preferences (4)**. The message **Preferences saved** appears.

   ![Optional features page with Live Response, Live Response for Servers and the Save preferences button highlighted](./media/lab3-t7s4.png)

   > **Note:** If the toggles are already on, keep them as they are. The labels can also read **Enable live response** and **Enable live response for servers**.

1. Go to **Assets (1)** > **Devices (2)**.

   ![Defender portal left menu with Assets and Devices highlighted](./media/lab4-t4s4a.png)

1. Select the lab VM, **labvm (1)**, to open the device page.

   ![Device inventory with the labvm device highlighted](./media/lab4-t4s4b.png)

   > **Note:** In some portal versions, the device list is under **Endpoints** > **Device inventory**.

1. At the top right of the device page, select **More actions (1)** (the ellipsis), and then select **Initiate Live Response Session (2)**. A command console opens. Wait until it shows **Session established** and the page shows **Connected**.

   ![Device page actions menu with Initiate Live Response Session highlighted](./media/lab3-t7s6.png)

   > **Note:** If **Initiate Live Response Session** is unavailable, wait a few minutes after you saved the optional features in Step 4, and reload the device page. In the lab test it took about five minutes.

1. In the console, type `help` and press **Enter**.

   **Expected Output:** A list of the commands you can use, such as `processes`, `registry`, `scheduledtasks` and `services`, each with a short description.

   ![Live response console with the help output](./media/lab3-t7s7.png)

1. Type `processes` and press **Enter**.

   **Expected Output:** A table of the processes running on the lab VM. Look for `msedge.exe`, your browser, and the Defender for Endpoint sensor processes, such as `MsSense.exe` and `SenseIR.exe` **(1)**.

   ![Live response console with the processes output and the SenseIR.exe row highlighted](./media/lab3-t7s8.png)

1. Type the following command and press **Enter**:

   ```
   dir C:\Users\Public\Documents
   ```

   **Expected Output:** The folder listing includes `FAB-LR-Evidence.txt` **(1)** with a small size.

1. Type the following command and press **Enter**:

   ```
   getfile "C:\Users\Public\Documents\FAB-LR-Evidence.txt"
   ```

   **Expected Output:** The console reports **File download started (2)**, and Microsoft Edge downloads the file to the **Downloads** folder of the lab VM. In a real case, this is how an analyst collects a script or a log from a Fabrikam device.

   ![Live response console with the FAB-LR-Evidence.txt listing and File download started highlighted](./media/lab3-t7s10.png)

   > **Note:** If Microsoft Edge asks whether to keep the file, select **Keep**. The download can be packed in a compressed file, depending on the portal version.

1. Select the **Command log (1)** tab. Confirm that it lists the commands you ran, such as `connect`, `processes`, `dir` and `getfile`, each with a check mark in the **Status** column, which means **Completed**. This is the session log: every command is recorded with its start time and duration. The `help` command is not logged.

   ![Live response Command log tab with the session commands](./media/lab3-t7s11.png)

1. Select **Disconnect session**, and then select **Confirm (1)**.

   ![Disconnect session dialog with the Confirm button highlighted](./media/lab3-t7s12.png)

## Task 8: Verify the Tuning and Close the Test Cases

In this task, you will check that the tuned detection paged Contoso MSS for the unapproved rule only, close the two test cases with a classification, and remove both test rules from the depot NSG.

1. In the Defender portal, select **Cases** > **Incident**, and select **Refresh (1)**. Find the new `FAB - Inbound rule added to depot NSG` incident case, created after the time you wrote down in Task 4, Step 7. The closed case from Lab 2, Task 7 is older. There is no second new case for `Allow-HTTPS-Depot`. Write down its **Case ID** from the **Case ID** column, and then open the new case **(2)**. The number after **ID** in the case title is the incident ID, which can differ.

   ![Cases page with Refresh and the new FAB incident case highlighted](./media/lab3-t8s1.png)

   > **Note:** If there is no new case yet, run the query in Step 4 first. If it shows the `allow-ssh-any` row, the alert is on its way: do Steps 9 to 11, and then come back to this step. If the query shows `allow-ssh-any` but there is still no new case 30 minutes after Task 4, Step 7, open **Allow-SSH-Any** in the Azure portal, change **Priority** to `121`, select **Save**, do Steps 9 to 14, and check again.

1. Under **Artifacts**, select **Alerts (1)**, and then select the alert **FAB - Inbound rule added to depot NSG (2)**.

   ![Case Alerts list with the FAB alert highlighted](./media/lab3-t8s2a.png)

1. On the alert page, in the right pane, confirm that **Cloud Resources** lists **allow-ssh-any (1)**. Under **Comments & history**, find the **API Action** comment **Contoso MSS enrichment (2)** that the playbook added.

   ![Alert pane with the allow-ssh-any resource and the Contoso MSS enrichment comment highlighted](./media/lab3-t8s2.png)

1. Prove that the approved change was filtered and not simply missed. Go to **Investigation & response** > **Hunting** > **Advanced hunting**, paste the following query in a new query tab, and select **Run query (1)**. It lists every depot NSG rule change of the last 2 hours and looks up each rule name in the watchlist.

   ```
   let Approved = _GetWatchlist('FAB-Approved-Changes')
       | project RuleName = tolower(tostring(RuleName)), ChangeTicket = tostring(ChangeTicket);
   AzureActivity
   | where TimeGenerated > ago(2h)
   | where OperationNameValue =~ "MICROSOFT.NETWORK/NETWORKSECURITYGROUPS/SECURITYRULES/WRITE"
   | where ActivityStatusValue in~ ("Success", "Succeeded")
   | where _ResourceId has "fab-depot-nsg"
   | extend RuleName = tolower(tostring(split(_ResourceId, "/")[-1]))
   | lookup kind=leftouter Approved on RuleName
   | project TimeGenerated, RuleName, ChangeTicket, Caller
   ```

   **Expected Output:** The results **(2)** show a row for `allow-https-depot` with the change ticket `CHG-2041`, and a row for `allow-ssh-any` with an empty **ChangeTicket**. A row for `allow-rdp-any` from Lab 2 can also appear. Both of your changes reached the workspace, and only the one without a ticket raised an alert.

   ![Advanced hunting results with the allow-https-depot and allow-ssh-any rows highlighted](./media/lab3-t8s3.png)

   > **Note:** If a new case also appears for `Allow-HTTPS-Depot`, check that the watchlist spells the rule name exactly and that the `_GetWatchlist` query in Task 2, Step 13 returns it. The watchlist was probably not available yet when the rule ran. Contact CloudLabs support at cloudlabs-support@spektrasystems.com.

1. Select **Cases** > **Incident**, and open the incident case from Step 1. Open the classification list **Not set (1)** next to the assignee, point to **Benign Positive (2)**, and select **Security Testing (3)**. You added this rule yourself to test the tuning.

   ![Classification list with Not set, Benign Positive and Security Testing highlighted](./media/lab3-t8s4.png)

   > **Note:** Classification and determination names can vary by tenant. If **Security Testing** is not offered, select **Other** under **Benign Positive**.

1. Open the **Status** list (it shows **New**) and select **Closed (1)**.

   ![Status list with Closed highlighted](./media/lab3-t8s5a.png)

1. In the **Closing notes** dialog, enter the following text in **Closing notes (1)** and select **Save (2)**:

   ```
   Tuning test. Allow-SSH-Any is not on FAB-Approved-Changes and raised one alert. Approved change Allow-HTTPS-Depot raised none. Contoso MSS removes both test rules from the depot NSG.
   ```

   ![Closing notes dialog with the notes and Save highlighted](./media/lab3-t8s5.png)

1. Confirm that the case header shows the status **Closed (1)**.

   ![Case header with the Closed status highlighted](./media/lab3-t8s6.png)

1. Select **Cases** > **Incident** and open the incident case with the **FAB - Recon test command on a device** alert, with the **Case ID** you wrote down in Task 6, Step 3. Under **Artifacts**, select **Alerts**, and open the **FAB - Recon test command on a device** alert. Select **Manage alert (1)**.

   ![Alert page with the Manage alert button highlighted](./media/lab3-t8s9c.png)

   > **Important:** Resolve the recon alert, not the whole case. Defender often adds the recon alert to an existing case for the lab VM, such as the Lab 1 detection test case, and Lab 4, Task 6 still uses the other alerts in that case.

1. In the **Manage alert** pane, set **Status** to **Resolved**. Open **Classification**, and select **Security testing (1)** under **Informational, expected activity**. The alert uses these older classification names, while the case uses **Benign Positive**.

   ![Manage alert classification list with Security testing under Informational, expected activity highlighted](./media/lab3-t8s9b.png)

1. Check that **Status (1)** shows **Resolved** and **Classification (2)** shows **Informational, expected activity - Security testing**. In **Comment (3)**, enter the following text, and then select **Save (4)**:

   ```
   Contoso MSS detection test with the FAB-RECON-TEST marker. Custom detection raised the alert and started an antivirus scan automatically. Evidence collected with live response.
   ```

   ![Manage alert pane with Status Resolved, the Security testing classification, the comment and the Save button highlighted](./media/lab3-t8s9d.png)

1. Switch to the Azure portal tab. In `fab-depot-nsg-<inject key="DeploymentID" enableCopy="false"/>`, under **Settings**, select **Inbound security rules (1)**.

   ![NSG menu with Inbound security rules highlighted](./media/lab3-t8s9.png)

1. Select the check boxes of **Allow-HTTPS-Depot** and **Allow-SSH-Any (1)**, select **Delete (2)**, and then select **Yes (3)**. Confirm that only the default rules remain. The portal records the deletion as a change to the network security group (`NETWORKSECURITYGROUPS/WRITE`), not as a new security rule, so it does not raise an alert.

   ![Inbound security rules with both test rules selected, Delete and Yes highlighted](./media/lab3-t8s10.png)

1. If **SOC optimization** showed no recommendations in Task 1, select **SOC optimization (1)** in the Defender portal again. If a recommendation is listed now, select **View details** on one card and select **Change status** > **Mark as in progress**, as in Task 1. If the list is still empty, continue: recommendations can take up to 48 hours to appear for a new workspace.

   ![Defender portal left menu with SOC optimization highlighted](./media/lab3-t8s11.png)

## Review

In this lab, you completed the following:

- Reviewed the SOC optimization metrics and recommendations for Fabrikam's workspace.
- Created the watchlist `FAB-Approved-Changes` from a CSV file of approved inbound rules, and queried it in advanced hunting.
- Tuned the analytics rule **FAB - Inbound rule added to depot NSG** to skip rules on the watchlist, compare rule names without regard to letter case, and raise one alert per change without suppression.
- Added the approved rule `Allow-HTTPS-Depot` and the unapproved rule `Allow-SSH-Any` to the depot NSG.
- Created the custom detection rule **FAB - Recon test command on a device** with Continuous (NRT) frequency and an automated antivirus scan.
- Triggered the custom detection and confirmed the alert, the incident case and the antivirus scan in the Action center.
- Turned on live response, opened a session on the lab VM, ran `help`, `processes`, `dir` and `getfile`, and reviewed the command log.
- Confirmed that only the unapproved rule raised an alert, closed both test cases with a classification and closing notes, and deleted both test rules.

You can now tell Fabrikam's IT manager that approved changes on the watchlist no longer page anyone, that every other inbound rule on a depot NSG still raises an enriched alert, and that a suspicious command on a Fabrikam device starts an antivirus scan within minutes, with live response ready for the analyst.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![Next button](./media/502.png)

## You have successfully completed the lab
