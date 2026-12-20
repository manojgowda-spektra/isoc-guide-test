# Lab 1 - Onboard a customer to ISOC and connect its data

### Estimated Duration: 60 Minutes

## Overview

> **Scenario:** "Can you start monitoring us on Monday without buying a separate SIEM, and will you see it if someone opens our depot network to the internet?" - CIO, Fabrikam Logistics

Contoso MSS takes over 24x7 monitoring for Fabrikam Logistics next Monday, and Fabrikam already pays for Microsoft 365 E5. In this lab, you onboard Fabrikam's first device to Microsoft Defender for Endpoint, create the ISOC workspace from the Defender portal, and prove that you can query Fabrikam's Defender data and catch a live detection without a separate SIEM. You then stream Fabrikam's Azure activity into the workspace, write a detection for new inbound rules on Fabrikam's depot network security group, and add UEBA to Fabrikam's Microsoft 365 E5 data. In Lab 2, you trigger this detection with a simulated attack and automate the response.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Onboard Fabrikam's first device
- Task 2: Create the ISOC workspace
- Task 3: Verify the workspace
- Task 4: Query Fabrikam's Defender data without a connector
- Task 5: Run a safe detection test
- Task 6: Install the Azure Activity solution
- Task 7: Connect the Azure Activity data connector
- Task 8: Create the depot NSG detection
- Task 9: Add UEBA to Microsoft 365 E5 data

## Task 1: Onboard Fabrikam's First Device

In this task, you will onboard the lab VM to Microsoft Defender for Endpoint, so that Fabrikam has a real device reporting to Defender before monitoring starts.

1. On the taskbar of the lab VM, select **Search (1)** and type `Edge`.

   ![Taskbar of the lab VM with Edge typed in the Search box](./media/lab1-t1s1.png)

1. In the search results, select **Microsoft Edge (1)**.

   ![Search results with Microsoft Edge highlighted under Best match](./media/lab1-t1s1b.png)

1. If Microsoft Edge shows first-run screens, select the button listed for each screen until a new tab opens.

   - On **Make Microsoft Edge your own**, **Get to your favorite sites faster**, and **Make browsing feel familiar**, select **Continue (1)**.

     ![Continue button of a Microsoft Edge first-run screen](./media/lab1-t1s2a.png)

   - On **Sign in to sync your browsing data**, select **Continue without signing in (1)**.

     ![Sign in and Continue without signing in buttons with Continue without signing in highlighted](./media/lab1-t1s2c.png)

   - On **Your Google data in Edge**, select **Continue without data (1)**.

     ![Import your data and Continue without data buttons with Continue without data highlighted](./media/lab1-t1s2d.png)

1. In the address bar, go to `https://security.microsoft.com`. Enter the email in **Email, phone, or Skype (1)**, and then select **Next (2)**.

   - **Email:** <inject key="AzureAdUserEmail" enableCopy="true"/>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword" enableCopy="true"/>

   ![Microsoft Sign in page with the email entered and the Next button highlighted](./media/lab1-t1s3a.png)

1. Enter the Temporary Access Pass in **Temporary Access Pass (1)**, and then select **Sign in (2)**.

   ![Enter Temporary Access Pass page with the Temporary Access Pass box and the Sign in button highlighted](./media/lab1-t1s3b.png)

1. If a **Save your password?** prompt appears, select **Not now (1)**.

   ![Save your password prompt with Not now highlighted](./media/lab1-t1s4.png)

1. When **Stay signed in?** appears, select **Yes (1)**.

   ![Stay signed in page with Yes highlighted](./media/lab1-t1s4c.png)

1. If **Sign in to Microsoft Edge** appears, select **No, thanks (1)**.

   ![Sign in to Microsoft Edge prompt with No, thanks highlighted](./media/lab1-t1s4b.png)

1. In the Microsoft Defender portal, if the left menu is hidden, select **Show navigation (1)**.

   ![Microsoft Defender navigation rail with Show navigation highlighted](./media/lab1-t1s5a.png)

1. In the left menu, select **Setup & configuration (1)**, and then select **Settings (2)**.

   ![Setup & configuration expanded in the left menu with Settings highlighted](./media/lab1-t1s5b.png)

   > **Note:** In some versions of the portal, **Settings** is under **System** instead of **Setup & configuration**.

1. On the **Settings** page, select **Endpoints (1)**.

   ![Settings page with Endpoints highlighted](./media/lab1-t1s5c.png)

   > **Note:** The first visit to the **Endpoints** settings can take a few minutes while Defender for Endpoint finishes setting up for the tenant. Wait on the page until the settings menu appears.

1. Under **Device management**, select **Onboarding (1)**.

   ![Endpoints settings menu with Onboarding under Device management highlighted](./media/lab1-t1s6.png)

1. On the **Onboarding** page, set up the package:

   - Under **Step 1: Select an operating system to start deployment**, select **Windows Server 2019, 2022, and 2025 (1)**. The lab VM runs Windows Server 2022. Do not select the option named only **Windows**, because it starts a different deployment tool.
   - If **Connectivity type** is shown, keep **Streamlined** or **Standard**, whichever is selected.
   - For **Deployment method**, confirm that **Local Script (for up to 10 devices) (2)** is selected.
   - Select **Download onboarding package (3)**. Microsoft Edge saves `GatewayWindowsDefenderATPOnboardingPackage.zip` to the **Downloads** folder.

   ![Onboarding page with Windows Server 2019, 2022, and 2025, Local Script (for up to 10 devices), and Download onboarding package highlighted](./media/lab1-t1s10.png)

1. Open **File Explorer** and go to **Downloads**. Right-click `GatewayWindowsDefenderATPOnboardingPackage.zip` **(1)**, and then select **Extract All (2)**. File Explorer may hide the `.zip` extension.

   ![Downloads folder with the onboarding package and Extract All in its shortcut menu highlighted](./media/lab1-t1s11.png)

1. In **Extract Compressed (Zipped) Folders**, select **Extract (1)**.

   ![Extract and Cancel buttons of the Extract Compressed (Zipped) Folders dialog with Extract highlighted](./media/lab1-t1s11b.png)

1. In the extracted folder, right-click `WindowsDefenderATPLocalOnboardingScript.cmd` **(1)**, and then select **Run as administrator (2)**. File Explorer may hide the `.cmd` extension. If **User Account Control** asks whether to allow the app to make changes, select **Yes**.

   ![Extracted folder with the onboarding script and Run as administrator in its shortcut menu highlighted](./media/lab1-t1s12.png)

1. When the script asks you to confirm, type `Y` and press **Enter**. Confirm that the window shows **Successfully onboarded machine to Microsoft Defender for Endpoint (1)**, and then press any key when **Press any key to continue . . .** appears. The window closes.

   ![Command Prompt window of the onboarding script showing Successfully onboarded machine to Microsoft Defender for Endpoint](./media/lab1-t1s13.png)

   > **Note:** The lab VM can take 5 to 30 minutes to appear in **Assets** > **Devices**. Do not wait for it. Continue with Task 2. You check the device in Task 4 and again at the start of Task 6.

## Task 2: Create the ISOC Workspace

In this task, you will create the ISOC workspace from the Defender portal. Fabrikam needs it for the capabilities that a workspace adds, such as Azure data and UEBA later in this lab.

1. In the Microsoft Defender portal, go to **Setup & configuration** > **Settings**, and then select **Microsoft Sentinel (1)**.

   ![Settings page with Microsoft Sentinel highlighted](./media/lab1-t2s1a.png)

1. Confirm that **SIEM workspaces (1)** is selected in the left menu of the Microsoft Sentinel settings.

   ![Microsoft Sentinel settings menu with SIEM workspaces selected](./media/lab1-t2s1b.png)

   > **Important:** The **SIEM workspaces** page can show an **Opt in to ISOC** button. Do not select it. Opting in is meant for existing Microsoft Sentinel deployments, converts every Microsoft Sentinel workspace in the tenant to ISOC, and cannot be undone. You create a new ISOC workspace instead.

1. If **+ Create workspace** is shown on the page, select it. Otherwise, select **More options (...) (1)**, and then select **Create workspace (2)**.

   ![SIEM workspaces page with no workspace listed, the More options menu open and Create workspace highlighted](./media/lab1-t2s2.png)

1. In **Connect Microsoft Sentinel to Defender**, confirm that **Subscription (1)** shows the Azure subscription for this lab. It is selected for you.

   > **Note:** If the dialog reports a permissions error, your lab account is missing a required Azure role. Contact CloudLabs support at cloudlabs-support@spektrasystems.com.

1. Under **Workspace details (2)**, confirm that the resource group is **Microsoft-Sentinel-Resource-Group**, the workspace is **Microsoft-Sentinel-Workspace**, and the region is **East US**. Do not change the defaults, because later labs use these names.

   > **Note:** If your setup shows different values, write them down and use them wherever this guide says **Microsoft-Sentinel-Workspace**, **Microsoft-Sentinel-Resource-Group**, or **East US**.

1. Select **Connect (3)**.

   ![Connect Microsoft Sentinel to Defender dialog showing the lab subscription, the default workspace details in East US and the Connect button](./media/lab1-t2s4.png)

1. Wait for provisioning to finish. The setup shows **Connecting the workspace** and can take a few minutes.

1. When **Your trial is ready** appears, select **Close (1)**. The **SIEM workspaces** page is shown again.

   ![Your trial is ready dialog with the Close button highlighted](./media/L01-T5-03-trial-ready.png)

## Task 3: Verify the Workspace

In this task, you will confirm that the new workspace is connected to the Defender portal, which is the proof the Fabrikam CIO needs that no separate SIEM is involved.

1. On the **SIEM workspaces** page from Task 2, confirm that **Microsoft-Sentinel-Workspace (1)** is listed and marked **Primary**, and that the **Status** column shows **Connected (2)**.

   ![SIEM workspaces page showing Microsoft-Sentinel-Workspace as Primary with the status Connected](./media/L01-E2-T2-02-siem-workspaces-connected.png)

1. Open a new tab and go to `https://portal.azure.com`. If you are asked to sign in, use the same email and Temporary Access Pass.

1. In the search box at the top, type `Log Analytics workspaces`, and then select **Log Analytics workspaces (1)** under **Services**.

   ![Azure portal search results with Log Analytics workspaces highlighted under Services](./media/lab1-t3s4.png)

1. Confirm that **Microsoft-Sentinel-Workspace (1)** exists in **Microsoft-Sentinel-Resource-Group (2)** in **East US (3)**. The list can also show other workspaces.

   ![Log Analytics workspaces list showing Microsoft-Sentinel-Workspace in Microsoft-Sentinel-Resource-Group in East US](./media/L01-E2-T2-03-azure-log-analytics-workspaces.png)

1. Close the Azure portal tab and return to the Defender portal tab.

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="cdb56a55-62e1-47b1-8a9a-761737b053c5" />

## Task 4: Query Fabrikam's Defender Data Without a Connector

In this task, you will use advanced hunting to query the lab VM's Defender for Endpoint data directly, without a data connector, and confirm that Azure data is not there yet.

1. On the lab VM, select **Start**, type `cmd`, and open **Command Prompt**. Run the following command, write down the computer name it returns, and then close the window.

   ```
   hostname
   ```

1. In the Defender portal, go to **Investigation & response** > **Hunting** > **Advanced hunting**. If a dialog such as **Try out guided hunting** or **Introducing Copilot Threat Hunting Assistant** opens, select **Not now** or **Close**.

1. On the query tab, paste the following query. Replace `<hostname>` with the computer name from step 1, and then select **Run query (1)**. The query returns the newest record for the lab VM and shows that Defender for Endpoint sees it as onboarded.

   ```
   DeviceInfo
   | where Timestamp > ago(1d)
   | where DeviceName has "<hostname>"
   | summarize arg_max(Timestamp, *) by DeviceId
   | project Timestamp, DeviceName, OSPlatform, OSVersion, OnboardingStatus, SensorHealthState
   ```

1. Confirm that one row **(2)** is returned for the lab VM, with **OnboardingStatus** set to **Onboarded**.

   ![Advanced hunting results for the DeviceInfo query with one row for the lab VM and OnboardingStatus Onboarded](./media/lab1-t4s4.png)

   > **Note:** If the query returns no results, the lab VM has not reported yet. Continue with step 5 and the rest of this lab. You rerun these queries at the start of Task 6.

1. Select **New query** to open a new tab, paste the following query, replace `<hostname>` again, and select **Run query**. The query lists the ten processes that ran most often on the lab VM in the last day, which is raw endpoint telemetry that Fabrikam gets with its existing licenses.

   ```
   DeviceProcessEvents
   | where Timestamp > ago(1d)
   | where DeviceName has "<hostname>"
   | summarize Executions = count() by FileName
   | top 10 by Executions
   ```

1. Review the results. Expect common Windows processes, for example `svchost.exe` or `msedge.exe`. The exact list and counts vary.

   ![Advanced hunting results with the ten processes that ran most often on the lab VM](./media/lab1-t4s6.png)

1. Select **New query**, paste the following query, and select **Run query**.

   ```
   AzureActivity
   | take 10
   ```

1. Confirm that the query returns no results or an error that the table cannot be resolved. Fabrikam's Azure activity is not in the workspace yet, because no data connector exists. You connect it in Task 7.

   > **[SCREENSHOT PENDING: lab1-t4s8 | Advanced hunting showing the AzureActivity query with no results or a table resolution error | source: capture]**

## Task 5: Run a Safe Detection Test

In this task, you will run Microsoft's detection test on the lab VM to prove that a threat on a Fabrikam device reaches the Defender portal as an incident case.

1. On the lab VM, select **Start**, type `cmd`, right-click **Command Prompt**, and select **Run as administrator (1)**. If **User Account Control** asks for permission, select **Yes**.

   ![Start menu search for cmd with the Command Prompt shortcut menu open and Run as administrator highlighted](./media/lab1-t5s1.png)

1. Copy and run the following command. It simulates a download-and-run pattern: PowerShell tries to download a file from the lab VM itself (`127.0.0.1`) and start it. Nothing is downloaded and nothing on the lab VM is harmed. The Command Prompt window closes on its own.

   ```
   powershell.exe -NoExit -ExecutionPolicy Bypass -WindowStyle Hidden $ErrorActionPreference = 'silentlycontinue';(New-Object System.Net.WebClient).DownloadFile('http://127.0.0.1/1.exe', 'C:\\test-MDATP-test\\invoice.exe');Start-Process 'C:\\test-MDATP-test\\invoice.exe'
   ```

1. Wait about 10 minutes for the alert to appear. Meanwhile, in the Defender portal, select **Cases**, and then select the **Incident** tab. ISOC shows incidents as incident cases.

   > **Note:** The first time you open **Cases**, a **Welcome to Cases** pop-up can appear. Select **Got it**. If the list shows **No incident cases found**, remove the **Priority score** filter.

1. Select **Refresh** until an incident case for the lab VM appears **(1)**, with the severity **Medium**. Write down the incident case name and the number in the **Case ID** column. You investigate this incident with Security Copilot in Lab 4, Task 6.

   ![Cases Incident tab with the incident case for the lab VM highlighted](./media/lab1-t5s4.png)

   > **Note:** Defender names the case after what it found, for example **Execution incident on one endpoint**. If other alerts on the lab VM are correlated with it, the name can change, for example to **Multi-stage incident involving Execution & Discovery on one endpoint**.

1. Open the incident case, and under **Artifacts**, select **Alerts (1)**. Confirm that the list includes **[Test Alert] Suspicious Powershell commandline (2)** from Defender for Endpoint, usually with a second alert about the same PowerShell command.

   ![Incident case Alerts list with the test alert highlighted](./media/lab1-t5s5.png)

   > **Note:** You can also find the alert in **Investigation & response** > **Incidents & alerts** > **Alerts**. If no incident case or alert appears after 10 minutes, the lab VM may not have finished onboarding. Continue with Task 6 and check again there.

## Task 6: Install the Azure Activity Solution

In this task, you will install the Azure Activity solution from Content hub into the ISOC workspace, which adds the data connector that Fabrikam's Azure data needs.

1. If you are not signed in to the Microsoft Defender portal, go to `https://security.microsoft.com` in Microsoft Edge on the lab VM and sign in with the email and Temporary Access Pass, as in Task 1.

   - **Email:** <inject key="AzureAdUserEmail" enableCopy="true"/>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword" enableCopy="true"/>

1. Check the items from Tasks 4 and 5 that may not have been ready:

   - Go to **Assets** > **Devices** and confirm that the lab VM, **labvm (1)**, is listed.
   - If the `DeviceInfo` query in Task 4 returned no results, rerun it now in **Investigation & response** > **Hunting** > **Advanced hunting**.
   - If no incident case appeared in Task 5, select **Cases** > **Incident** and look for the lab VM's incident case. Write down its name and the number in the **Case ID** column for Lab 4, Task 6.

   ![Device inventory listing the lab VM labvm](./media/lab1-t6s2.png)

   > **Note:** If the lab VM is still missing after 30 minutes, contact CloudLabs support at cloudlabs-support@spektrasystems.com. You can complete most of Labs 2 to 6 without it. The tasks that use the lab VM tell you what to do.

1. Go to **Microsoft Sentinel (1)** > **Content management** > **Content hub (2)**.

   ![Left menu with Microsoft Sentinel expanded and Content hub highlighted under Content management](./media/lab1-t6s3.png)

1. In **Search (1)**, type `Azure Activity` and press **Enter**.

   ![Content hub search box with Azure Activity typed](./media/lab1-t6s4.png)

1. Select the **Azure Activity (1)** solution. The details panel opens and shows the content it includes, for example one data connector.

   ![Content hub list with the Azure Activity solution highlighted](./media/lab1-t6s5.png)

1. In the details panel, select **Install (1)**.

   ![Azure Activity details panel with the Install button highlighted](./media/L02-T1-01-azure-activity-install.png)

1. Wait about a minute for the installation to complete, and then select **Refresh**. Confirm that the **Installed (1)** counter at the top shows **1**, and that the **Azure Activity (2)** data connector under the solution shows **Installed**. The solution row itself can show **Partially installed**.

   ![Content hub showing the Installed counter at 1 and the Azure Activity data connector with the status Installed](./media/L02-E1-T1-06-azure-activity-installed.png)

## Task 7: Connect the Azure Activity Data Connector

In this task, you will connect the Azure Activity data connector, so that every change to Fabrikam's Azure resources, such as a new firewall rule, arrives in the ISOC workspace.

1. In the Defender portal, select **Setup & configuration (1)** > **Data & connectors (2)**. If a **Find all connectors in one place** tip appears, select **Close**.

   ![Left menu with Setup & configuration expanded and Data & connectors highlighted](./media/lab1-t7s1.png)

1. Select the **Connectors (1)** tab, confirm that the **Workspace (2)** shown at the top is **Microsoft-Sentinel-Workspace**, and then select **Add a connector (3)**.

   ![Data & connectors page with the Connectors tab, the Microsoft-Sentinel-Workspace workspace, and Add a connector highlighted](./media/lab1-t7s2.png)

1. In **Search for content (1)**, type `Azure Activity` and select **Azure Activity (2)**.

   ![Add a connector pane with Azure Activity typed in the search box and the Azure Activity connector listed](./media/L02-E1-T2-03-add-connector-azure-activity.png)

1. In the panel that opens, select **Open connector page (1)**. The connector page opens in a new Azure portal tab.

   ![Azure Activity connector panel with the Open connector page button highlighted](./media/L02-E1-T2-04-azure-activity-flyout.png)

1. On the **Azure Activity** connector page, scroll to **2. Connect your subscriptions through diagnostic settings new pipeline** and select **Launch Azure Policy Assignment wizard (1)**. The **Assign policy** page opens.

   ![Azure Activity connector page with the Launch Azure Policy Assignment wizard button highlighted](./media/L02-E1-T2-05-connector-details-launch-wizard.png)

1. On the **Basics** tab, select the ellipsis (**...**) next to **Scope**. In the **Scope** pane, open the **Subscription (1)** list and select the Azure subscription for this lab (the only one listed). The field then shows **All selected**. Select **Select**.

   ![Scope pane with the lab subscription selected in the Subscription list, shown as All selected](./media/L02-E1-T2-06-policy-scope-pane.png)

1. Confirm that **Scope (1)** shows your subscription and **Policy definition (2)** shows **Configure Azure Activity logs to stream to specified Log Analytics workspace**. Leave the other values unchanged, including the empty **Version** field, and select **Next**.

   ![Assign policy Basics tab with the scope and the policy definition filled in](./media/L02-E1-T2-07-policy-basics-scope.png)

1. On the **Parameters** tab, select the ellipsis (**...**) next to **Primary Log Analytics workspace**. In the pane that opens, open the **workspaces (1)** list, select **Microsoft-Sentinel-Workspace (2)**, and then select **Select**.

   ![Primary Log Analytics workspace pane with Microsoft-Sentinel-Workspace selected in the workspaces list](./media/L02-E1-T2-08-policy-workspace-list.png)

1. Confirm that **Primary Log Analytics workspace (1)** shows **Microsoft-Sentinel-Workspace**, and select **Next**.

   ![Assign policy Parameters tab with Microsoft-Sentinel-Workspace as the primary Log Analytics workspace](./media/L02-E1-T2-09-policy-parameters.png)

1. On the **Remediation** tab, select **Create a remediation task (1)**, and then select **Next**. The remediation task applies the policy to the subscription that already exists.

   ![Assign policy Remediation tab with Create a remediation task selected](./media/L02-E1-T2-10-policy-remediation.png)

1. On the **Managed identity** tab, keep **System assigned managed identity (1)**, confirm that the location is **(US) East US (2)**, and then select **Review + create**.

   ![Assign policy Managed identity tab with System assigned managed identity and East US selected](./media/L02-E1-T2-11-policy-managed-identity.png)

1. Review the assignment and select **Create (1)**. When the assignment is created, the portal returns to the connector page. Close the Azure portal tab.

   ![Assign policy Review + create tab with the Create button highlighted](./media/L02-E1-T2-12-policy-review-create.png)

1. In the Defender portal, select **Investigation & response (1)** > **Hunting** > **Advanced hunting (2)**.

   ![Left menu with Investigation & response expanded and Advanced hunting highlighted under Hunting](./media/lab1-t7s14.png)

1. Paste the following query in a new query tab, and then select **Run query (1)**. The query counts the Azure operations that reached the workspace in the last hour.

   ```
   AzureActivity
   | where TimeGenerated > ago(1h)
   | summarize Events = count() by OperationNameValue
   | sort by Events desc
   ```

1. Confirm that the **Results** tab shows at least one row **(2)**. Any operation name counts. In Task 4, the same table returned nothing.

   ![Advanced hunting with the Run query button and the AzureActivity results listing operation names and event counts](./media/lab1-t7s15.png)

   > **Note:** The first events can take 20 to 30 minutes to arrive, sometimes longer, because the policy remediation task must run first. If the query returns no results, continue with Task 8 and run the query again before you start Task 9. You can also check **Setup & configuration** > **Data & connectors** > **Connectors** > **Azure Activity**: **Last data received** shows a date and time once data arrives.

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="273b9167-7f9f-4e12-951c-e71e52ed89eb" />

## Task 8: Create the Depot NSG Detection

In this task, you will create a scheduled analytics rule that raises a High severity alert whenever someone adds or changes an inbound rule on Fabrikam's depot network security group. This is the detection that answers the CIO's second question.

1. In the Defender portal, select **Microsoft Sentinel (1)** > **Configuration (2)** > **Analytics (3)**.

   ![Left menu with Microsoft Sentinel and Configuration expanded and Analytics highlighted](./media/lab1-t8s1.png)

1. Select **Create (1)** > **Scheduled query rule (2)**.

   ![Analytics page with the Create menu open and Scheduled query rule highlighted](./media/lab1-t8s2.png)

   The analytics rule wizard opens on the **General** step. A red **Validation failed** message shows at the top of the wizard on every step, even after you fill in the required fields. It stays until the last step, **Review + create**, where the portal checks the whole rule. Ignore it until then.

1. In **Name (1)**, enter the following value:

   ```
   FAB - Inbound rule added to depot NSG
   ```

1. In **Description (2)**, enter the following value:

   ```
   Detects a successful create or update of a security rule on a Fabrikam depot network security group.
   ```

1. Set **Severity (3)** to **High**.

   ![General step of the analytics rule wizard with the rule name, the description and Severity set to High](./media/L03-E1-T1-04-wizard-general-severity.png)

1. Open the **MITRE ATT&CK (1)** list and select the check box for the tactic **Defense Evasion**. Opening a firewall port weakens a defense, so this lab uses Defense Evasion. Select an empty part of the page to close the list.

   > **Note:** If your list offers techniques under the tactic, you can also select **T1562 - Impair Defenses**. This is optional.

1. Leave **Status (2)** set to **Enabled**, and select **Next : Set rule logic (3)**.

   ![MITRE ATT&CK showing Defense Evasion, Status Enabled and the Next : Set rule logic button](./media/lab1-t8s7.png)

1. In **Rule query**, paste the following query. It finds successful writes of a security rule on any network security group whose name contains `fab-depot-nsg`, and returns who made the change, from which IP address, and on which resource.

   ```
   AzureActivity
   | where OperationNameValue =~ "MICROSOFT.NETWORK/NETWORKSECURITYGROUPS/SECURITYRULES/WRITE"
   | where ActivityStatusValue in~ ("Success", "Succeeded")
   | where _ResourceId has "fab-depot-nsg"
   | project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, _ResourceId, OperationNameValue
   ```

1. Select **View query results (1)**.

   ![Rule query section with View query results highlighted](./media/lab1-t8s9a.png)

1. In the **Advanced hunting** panel that opens with your query, select **Run query (1)**.

   ![Advanced hunting panel opened from the analytics rule wizard with Run query highlighted](./media/lab1-t8s9.png)

   Expect **No results found in the specified time frame**, because Fabrikam's depot network security group does not exist yet. You create it in Lab 2, Task 1. Select **Cancel** to return to the wizard.

   > **Note:** If the results show an error instead, check that the query was pasted exactly. A table resolution error means no Azure Activity data has arrived yet; you can still save the rule.

1. Expand **Entity mapping** and select **Add new entity**. Set the entity to **Account (1)**, the identifier to **FullName**, and the column to **Caller**.

   > **Note:** If **FullName** is not offered, select **Name** as the identifier instead.

1. Select **Add new entity**. Set the entity to **IP (2)**, the identifier to **Address**, and the column to **CallerIpAddress**.

1. Select **Add new entity**. Set the entity to **Azure Resource (3)**, the identifier to **ResourceId**, and the column to **_ResourceId**.

   ![Entity mapping with the Account, IP and Azure Resource entities mapped to Caller, CallerIpAddress and _ResourceId](./media/lab1-t8s12.png)

1. Under **Query scheduling**, set **Run query every (1)** to `5` **Minutes** and **Lookup data from the last (2)** to `1` **Hours**. Keep **Start running** set to **Automatically**.

   ![Query scheduling with Run query every set to 5 Minutes and Lookup data from the last set to 1 Hours](./media/lab1-t8s13.png)

1. Under **Alert threshold**, keep **Generate alert when number of query results** set to **Is greater than** `0`.

1. Under **Event grouping**, select **Group all events into a single alert (1)**. The default is **Trigger an alert for each event**.

1. Under **Suppression**, turn **Stop running query after alert is generated (2)** to **On**, and set **Stop running query for** to `1` **Hours**. One attack then raises one alert, not one alert every 5 minutes.

   ![Alert threshold greater than 0, Group all events into a single alert selected, and suppression On for 1 hour](./media/lab1-t8s16.png)

1. Select **Next : Incident settings**. Confirm that **Create incidents from alerts triggered by this analytics rule (1)** is **Enabled**. Leave **Alert grouping** unchanged.

   ![Incident settings step with Create incidents from alerts triggered by this analytics rule set to Enabled](./media/lab1-t8s17.png)

1. Select **Next : Automated response**. Do not add anything; you add an automation rule in Lab 2. Select **Next : Review + create (1)**.

   ![Wizard buttons with Next : Review + create highlighted](./media/lab1-t8s18.png)

1. Wait until **Validation passed (1)** appears at the top of the page.

   ![Validation passed message at the top of the analytics rule wizard](./media/lab1-t8s19a.png)

1. Select **Save (1)**.

   ![Wizard buttons with Save highlighted](./media/lab1-t8s19b.png)

   > **Note:** In some portal versions, the button is named **Create**. If validation fails, select the step marked with a red icon, correct the value, and return to **Review + create**.

1. On the **Active rules (1)** tab of the **Analytics** page, confirm that **FAB - Inbound rule added to depot NSG (2)** is listed with the severity **High** and the status **Enabled**.

   ![Active rules tab listing FAB - Inbound rule added to depot NSG with High severity and status Enabled](./media/lab1-t8s20.png)

## Task 9: Add UEBA to Microsoft 365 E5 Data

In this task, you will turn on UEBA, sync Microsoft Entra ID, and connect the Microsoft Defender XDR and other available data sources to UEBA, so that Contoso MSS analysts see behavior context for the users in Fabrikam's alerts.

1. Before you start, rerun the `AzureActivity` query from Task 7, step 14 if it returned no results earlier.

1. In the Defender portal, select **Setup & configuration (1)** > **Settings (2)**.

   ![Left menu with Setup & configuration expanded and Settings highlighted](./media/lab1-t9s2.png)

1. Select **Microsoft Sentinel (1)**.

   ![Settings page with Microsoft Sentinel highlighted](./media/lab1-t9s3.png)

1. Select **UEBA (1)**.

1. Confirm that **Current selected workspace (2)** shows **Microsoft-Sentinel-Workspace**.

1. Turn on **Turn on UEBA feature (3)**.

   ![UEBA settings page with the UEBA tab, the current selected workspace and the Turn on UEBA feature toggle highlighted](./media/L02-E2-T2-03-ueba-off.png)

1. Under **1. Sync Microsoft Sentinel with at least one of the following directory services**, turn on **Microsoft Entra ID (1)**.

1. Confirm that the directory service shows the status **Sync enabled (2)**.

   ![Directory services sync with Microsoft Entra ID turned on and the status Sync enabled](./media/L02-E2-T2-07-ueba-entra-sync-enabled.png)

1. Under **2. Connect data sources**, in **Microsoft Sentinel data sources**, select **Connect available data sources (1)**. UEBA selects and connects every source that is ready.

   ![Connect data sources section with the Connect available data sources button](./media/lab1-t9s9.png)

   > **Note:** The section appears only after a directory service shows **Sync enabled**. Sources that show **Data source is not ingested to Sentinel** are skipped.

1. Wait a few seconds, scroll to the table, and confirm that **Device Logon Events (1)** shows the status **Connected**. **Common Security Log** also shows **Connected**.

   ![Microsoft XDR data sources table of the UEBA settings with Device Logon Events showing the status Connected](./media/L02-E2-T2-09-ueba-sources-connected.png)

1. In the same table, find **Azure Activity**, the source you connected in Task 7. If it shows **Not connected**, select its check box **(1)**, and then select **Connect (2)**. **Data sources connected successfully** appears and the status changes to **Connected**.

   ![Microsoft Sentinel data sources table with Azure Activity selected and the Connect button highlighted](./media/lab1-t9s11.png)

   > **Note:** **Azure Activity** can show **Data source is not ingested to Sentinel** for a while, even after the query in Task 7 returns rows. If it does, come back to this page and connect it after you finish Lab 2, Task 2.

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help.

<validation step="8c49a84c-b95a-42ab-b164-9056045a245f" />

## Review

In this lab, you completed the following:

- Onboarded the lab VM to Microsoft Defender for Endpoint with a local script.
- Created the ISOC workspace **Microsoft-Sentinel-Workspace** from the Defender portal.
- Verified that the workspace is connected and exists in Azure.
- Queried the lab VM's Defender data in advanced hunting without a connector, and confirmed that Azure activity is not there yet.
- Ran a safe detection test and found the incident case it raised.
- Installed the Azure Activity solution from Content hub into the ISOC workspace.
- Connected the Azure Activity data connector with an Azure Policy assignment and confirmed that Azure activity reaches the workspace.
- Created the scheduled analytics rule **FAB - Inbound rule added to depot NSG** with entity mapping, a 5-minute schedule and 1-hour suppression.
- Turned on UEBA, synced Microsoft Entra ID, and connected the available data sources to UEBA.

You can now tell the Fabrikam CIO that Contoso MSS monitors Fabrikam from the Defender portal with an ISOC workspace and the Defender data Fabrikam already licenses, with no separate SIEM to buy, and that any new inbound rule on a depot network security group raises a High severity alert in ISOC within minutes.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![Next button](./media/502.png)

## You have successfully completed the lab
