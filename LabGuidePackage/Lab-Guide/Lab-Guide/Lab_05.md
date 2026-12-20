# Lab 5 - Reduce Fabrikam's exposure

### Estimated Duration: 55 Minutes

## Overview

> **Scenario:** "We know who is coming after transportation companies. Now show me which of our weaknesses they would use first, and what we fix this week." - CISO, Fabrikam Logistics

In Lab 4, you hunted for Void Blizzard and checked an emerging threat against the lab VM. Fabrikam's CISO now wants Contoso MSS to move from reacting to reducing Fabrikam's attack surface. In this lab, you review the lab VM's exposure, pick the recommendation to fix this week and send it to Fabrikam's IT team as a remediation request, and record what Fabrikam defers with an exception and a planned Secure Score action. You then classify the lab VM as a critical asset, explore it on the attack surface map, and take a score and an action from an Exposure management initiative to the CISO. In Lab 6, Perception agents work with this exposure context, and you prepare the same device for vulnerability shielding.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Review the lab VM's exposure
- Task 2: Prioritize the lab VM's security recommendations
- Task 3: Request remediation for the top recommendation
- Task 4: Create an exception for a deferred recommendation
- Task 5: Plan the Void Blizzard action in Secure Score
- Task 6: Classify the lab VM as a critical asset
- Task 7: Explore the lab VM on the attack surface map
- Task 8: Review an Exposure management initiative for the CISO

## Task 1: Review the Lab VM's Exposure

In this task, you will review how exposed the lab VM is, which software on it has the most weaknesses, and whether the emerging threat you checked in Lab 4, Task 4 applies to it. The lab VM stands in for Fabrikam's depot devices.

> **Important:** In this lab, you only review and record on the lab VM's device page. Do not select **Isolate device**, **Contain device**, **Restrict app execution** or any other response action. These actions cut off the lab VM, and you work inside it.

1. In Microsoft Edge on the lab VM, select the **Address bar (1)**, and go to `https://security.microsoft.com`. If you are asked to sign in, enter the email and select **Next**, and then enter the Temporary Access Pass.

   - **Email:** <inject key="AzureAdUserEmail" enableCopy="true"/>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword" enableCopy="true"/>

   ![Microsoft Edge on the lab VM with the address bar showing the Defender portal address](./media/lab5-t1s1.png)

1. Select **Assets** > **Devices**. On the **All devices** tab, find the lab VM **(1)**, which has the computer name that you wrote down in Lab 1, Task 4. Write down its **Criticality level (2)**. It is probably empty now. You set it in Task 6.

   ![Device Inventory, All devices tab, with the lab VM and the Criticality level column highlighted](./media/lab5-t1s2.png)

1. Scroll the list to the right. Write down the lab VM's **Risk level (1)** and **Exposure level (2)**.

   ![Device Inventory scrolled to the right with the Risk level and Exposure level of the lab VM highlighted](./media/lab5-t1s2b.png)

   > **Note:** If a column is not shown, select **Customize columns**, select the column, and apply the change.

1. Select the lab VM to open its device page. On the **Overview (1)** tab, find the **Security assessments (2)** card. It shows the lab VM's exposure level, the number of active security recommendations and the number of discovered vulnerabilities by severity. A device's exposure level comes from the combined impact of its open security recommendations.

   ![Lab VM device page, Overview tab, with the Security assessments card highlighted](./media/lab5-t1s3.png)

   > **Note:** If the card shows no data, the first vulnerability assessment of the lab VM has not finished. It can take several hours after onboarding, and the software inventory updates every three to four hours. Do Tasks 6, 7 and 8 first, and then come back to this step and do Tasks 1 to 5. In that order, skip Task 7, step 3, and do it after Task 5.

1. Select the **Inventories (1)** tab, and then select **Software (2)**. The list is sorted by **Weaknesses (3)**, so the software with the most weaknesses is at the top **(4)**. Write down the name of that software and its number of weaknesses.

   > **Note:** If the list is sorted differently, select the **Weaknesses** column header, and then select **Sort descending**.

   ![Lab VM Inventories tab with Software, the Weaknesses column and the top software highlighted](./media/lab5-t1s4.png)

   > **Note:** Software that shows **Not available** under **Weaknesses** is not supported by vulnerability management, so it has no weakness data.

1. Select the name of the software with the most weaknesses. In the pane that opens, select **Open software page (1)**.

   ![Software details pane with Open software page highlighted](./media/lab5-t1s5a.png)

1. On the software page, review the **Discovered vulnerabilities (1)** tab name, which shows how many vulnerabilities the software has, and the number of **Exposed devices (2)**. Then return to the lab VM's device page with the browser's **Back** button.

   ![Software page with the Discovered vulnerabilities tab and Exposed devices highlighted](./media/lab5-t1s5.png)

1. Select the **Vulnerabilities (1)** tab. If you wrote down a CVE ID in Lab 4, Task 4, search for it again. Then clear the search, check that the list is sorted by **Severity (2)**, and write down the CVE ID at the top and whether its **Threats** icons show an exploit.

   ![Lab VM Vulnerabilities tab with the tab and the Severity column highlighted](./media/lab5-t1s6b.png)

   **Expected Output:** A list of CVEs on the lab VM with their severity and threat insights. The CVE from Lab 4, Task 4 is either listed, which means the lab VM is exposed to that emerging threat, or not listed. The exact CVEs vary with the lab VM's operating system and updates.

   > **Note:** If you wrote down "assessment pending" in Lab 4, Task 4, this tab now shows whether the lab VM is exposed. Correct your note for the CISO.

## Task 2: Prioritize the Lab VM's Security Recommendations

In this task, you will find the security recommendation that lowers the lab VM's exposure the most, check what makes it urgent, and choose a second recommendation that Fabrikam cannot fix this week. These two recommendations are the core of your answer to the CISO.

1. On the lab VM's device page, select the **Security recommendations (1)** tab. Write down the names of the first two recommendations in the list **(2)**. The list is not sorted by impact, so you compare the two in step 6 and decide which one Fabrikam fixes this week.

   ![Lab VM Security recommendations tab with the tab and the first two recommendations highlighted](./media/lab5-t2s1.png)

   > **Note:** If the tab shows only one recommendation, it is the fix recommendation for Task 3, and in Task 4 you select any other recommendation from the organization's **Recommendations** page.

1. Select **Exposure management (1)** > **Vulnerability management** > **Overview (2)**.

   ![Defender menu with Exposure management and the Vulnerability management Overview item highlighted](./media/lab5-t2s2.png)

   > **Note:** In some tenants, vulnerability management is under **Endpoints** > **Vulnerability management**, the overview page is named **Dashboard**, and the recommendations page is **Endpoints** > **Vulnerability management** > **Recommendations**. Use those pages wherever this lab says **Exposure management**.

1. On the **Endpoint exposure score** card, write down Fabrikam's exposure score **(1)**. Lower is better: 0 to 29 is low, 30 to 69 is medium, and 70 to 100 is high.

   ![Endpoint exposure score card with the score highlighted](./media/lab5-t2s2c.png)

1. Scroll down to **Top endpoints recommendations**. Check whether the recommendations from step 1 are listed. The card shows only the three recommendations with the most impact for the whole organization, so it can list one of them and not the other.

   ![Top endpoints recommendations card](./media/lab5-t2s2b.png)

1. Select **Exposure management** > **Recommendations**. Select the **Devices (1)** tab, and then select **Vulnerabilities (2)** for a software update, or **Misconfigurations** for a configuration change. Enter the name of one of the two recommendations from step 1 in the search box **(3)**, and select it in the list **(4)**. A details pane opens.

   ![Recommendations page with the Devices tab, Vulnerabilities, the search box and the Windows Server recommendation highlighted](./media/lab5-t2s3b.png)

1. In the details pane, under **Details (1)**, review the following, and write down what you find. Then close the pane, search for the other recommendation from step 1, and review its details in the same way.

   - **Exploit available:** whether a public exploit exists. A public exploit means that an attacker does not have to write their own.
   - **Exposed devices:** the lab VM is counted. In Fabrikam's 14 depots, this count is how many devices the fix covers.
   - **Impact:** how much the exposure score drops (the down arrow) and the Secure Score for devices rises (the plus sign) when the recommendation is implemented.

   ![Recommendation details pane with the Details section highlighted](./media/lab5-t2s3.png)

   Compare the **Impact** of the two recommendations. The one with the larger impact is the **fix recommendation**, which you send to Fabrikam's IT team in Task 3. The other one is the **defer recommendation**, which Fabrikam defers in Task 4. Write down which is which.

   > **Note:** In the general section of the pane, **Related threats** lists the threat analytics reports that are linked to the recommendation's weaknesses. Compare them with the emerging threat from Lab 4, Task 4.

1. Open the details pane of the fix recommendation again, and select **Open software page**. For an operating system such as Windows Server, select the **Missing KBs (1)** tab to see the security updates **(2)** that fix its vulnerabilities. For an application such as Microsoft Edge, select the **Event timeline** tab instead, and look for events such as a new vulnerability or a new public exploit.

   ![Windows Server 2022 software page with the Missing KBs tab and the missing security updates highlighted](./media/lab5-t2s5.png)

   > **Note:** Void Blizzard, the actor from Lab 4, gets in with stolen credentials and credential phishing, not with unpatched software, so do not expect it on an endpoint recommendation. You handle the Void Blizzard recommended action in Task 5. If the fix recommendation is a configuration change, it has no software page. Skip this step.

## Task 3: Request Remediation for the Top Recommendation

In this task, you will send the top recommendation to Fabrikam's IT team as a remediation request with a due date, and track it. This is "what we fix this week" for the CISO.

1. On the **Exposure management** > **Recommendations** page, enter the name of the fix recommendation from Task 2 in the search box, and select it. In the details pane, select **Request remediation (1)**.

   ![Recommendation details pane with the Request remediation button highlighted](./media/lab5-t3s1.png)

   > **Note:** In some portal versions, the button is named **Remediation options**.

1. On **Remediation request**, keep the **Remediation options** value that the form suggests, for example **Software update (recommended)**, and enter the following values:

   - **Remediation due date (1):** select the calendar icon, and then select the date one week from today.
   - **Priority (2):** select **High**.
   - **Add notes (3):** enter the following value.

     ```
     FAB-001: Fix this week. Contoso MSS request for Fabrikam Logistics depot devices.
     ```

   Then select **Next (4)**.

   ![Remediation request form with the due date, the priority, the notes and the Next button highlighted](./media/lab5-t3s2.png)

   > **Note:** Do not select **Enable Intune connection** under **Task management tools**. Fabrikam's lab tenant does not manage the lab VM with Intune. The request is still tracked in the Defender portal. If you choose **Attention required** as the remediation option, the request has no due date and creates no activity to track, so keep the suggested option.

1. On **Review and finish**, check the values, and then select **Submit (1)**. When **Remediation activities created** appears, select **Done**. Submitting the request creates a remediation activity. It does not change anything on the lab VM.

   ![Review and finish page with the Submit button highlighted](./media/lab5-t3s3.png)

1. Select **Exposure management** > **Vulnerability management** > **Remediation**. On the **Activities** tab, select the activity for the fix recommendation **(1)**. In the pane, check the progress, the priority, the remaining time until due and your `FAB-001` note **(2)**.

   **Expected Output:** A remediation activity for the fix recommendation, with the priority **High**, a due date seven days from today, **Device remediation progress** at **0/1** and your note.

   ![Remediation page, Activities tab, with the new activity and its details highlighted](./media/lab5-t3s4.png)

   > **Note:** Do not select **Mark as completed**. In a real engagement, Fabrikam's IT team installs the fix, and the activity completes when the devices report the fix, which can take several hours for software changes and up to 24 hours for configuration changes.

## Task 4: Create an Exception for a Deferred Recommendation

In this task, you will record that Fabrikam defers the defer recommendation from Task 2 to its next change window. An exception with a justification and an end date keeps the deferral visible and stops it from hiding forever.

1. On the **Exposure management** > **Recommendations** page, select the **Devices (1)** tab, select **Vulnerabilities (2)** or **Misconfigurations** as in Task 2, enter the name of the defer recommendation from Task 2 in the search box **(3)**, and select it **(4)** to open the details pane.

   ![Recommendations page with the Devices tab, Vulnerabilities, the search box and the Edge recommendation highlighted](./media/lab5-t4s1.png)

1. In the details pane, select **Exception options (1)**.

   ![Recommendation details pane with the Exception options button highlighted](./media/lab5-t4s2.png)

1. In **Create exception**, enter the following values:

   - **Justification (1):** select **Planned remediation (grace)**, which means that the fix is planned but is waiting for execution or approval.
   - **Provide justification context (2):** the box fills with suggested text. Select all of the text, and replace it with the following value.

     ```
     FAB-001: Deferred to the next depot change window. Approved by the Fabrikam CISO.
     ```

   - **Exception duration (3):** select **30 days**, the shortest duration offered.

   Then select **Submit (4)**.

   ![Create exception pane with the justification, the justification context, the duration and the Submit button highlighted](./media/lab5-t4s3.png)

   > **Important:** An exception's duration cannot be extended. When it ends, the recommendation becomes active again, and Fabrikam must fix it or create a new exception.

1. On **Exception was created**, select **Done (1)**. The exception is global, so it applies to all device groups. Fabrikam's tenant has one onboarded device in this lab.

   ![Exception was created message with the Done button highlighted](./media/lab5-t4s5.png)

1. Select **Exposure management** > **Vulnerability management** > **Remediation**, and then select the **Exceptions (1)** tab. Select the new exception **(2)** to open its details **(3)**.

   **Expected Output:** An exception for the defer recommendation with the status **In effect**, the justification **Planned remediation (grace)**, your `FAB-001` justification context and an expiry date 30 days from today.

   ![Remediation page, Exceptions tab, with the new exception and its details highlighted](./media/lab5-t4s6.png)

   > **Note:** The exception can take up to an hour to change the exposed device count and the exposure score. The recommendation's state changes to **Full exception**. If the recommendation is also a Secure Score action in the **Device** category, Secure Score shows the exception's justification as the action's status within about two hours.

## Task 5: Plan the Void Blizzard Action in Secure Score

In this task, you will record that Fabrikam plans the Void Blizzard recommended action that you wrote down in Lab 4, Task 2, and see how the planned action raises Fabrikam's Secure Score. Void Blizzard gets in with credential phishing, so this action protects Fabrikam where the actor attacks, not on the endpoint.

1. In a new browser tab, go to `https://security.microsoft.com/securescore`. On the **Overview (1)** tab, find the **Your secure score** tile, and write down the percentage and the points achieved out of the points possible **(2)**.

   ![Microsoft Secure Score Overview tab with the secure score and points achieved highlighted](./media/lab5-t5s1.png)

   > **Note:** In the portal navigation, Secure Score is under **Exposure management** > **Secure score**.

1. On the **Your secure score** tile, select **Include**, and then select **Planned score (1)**. Select anywhere outside the list to close it. The graph now also shows the score that Fabrikam reaches when its planned actions are completed.

   ![Include list with Planned score selected](./media/lab5-t5s2.png)

1. Select the **Recommended actions (1)** tab. In the search box **(2)**, enter the recommended action that you wrote down in Lab 4, Task 2, for example `Safe Links`. Select an action **(3)** whose status is **To address**. A details pane opens.

   ![Recommended actions tab with the search box and a Safe Links action with the status To address highlighted](./media/lab5-t5s3.png)

   > **Note:** If the action that you wrote down already shows **Completed**, Fabrikam has it in place already. Select another action from the search results with the status **To address**, or filter the list by the **Apps** category and select any action with the status **To address**.

1. Review the **User impact (1)** of the action, and under **Details (2)**, its points, category, product and the attacks it protects against. Do not select **Manage**. You do not change Fabrikam's configuration in this task.

   ![Recommended action details pane with User impact and Details highlighted](./media/lab5-t5s4.png)

1. Select **Edit status & action plan (1)**.

   ![Recommended action details pane with Edit status and action plan highlighted](./media/lab5-t5s5a.png)

1. In **Status & action plan**, select **Planned (1)**. In **Action plan (2)**, enter the following value, and then select **Save and close (3)**.

   ```
   FAB-001: Planned this week. Reduces Void Blizzard credential phishing exposure.
   ```

   ![Status and action plan pane with Planned, the action plan and the Save and close button highlighted](./media/lab5-t5s5.png)

   > **Note:** Secure Score actions in the **Device** category have no status options. Those are handled in vulnerability management, as you did in Task 4. **Risk accepted** is the status for an action that Fabrikam decides never to implement, and it gives no points.

1. Close the details pane, select the **Overview** tab, and review the **Your secure score** tile and **Actions to review** again.

   **Expected Output:** **Actions to review** shows **Planned (1)** with one action, and **History (2)** lists your change of the action's status. The current score does not change until the action is implemented. If **Planned score** is still included, the graph shows the planned score next to the current score.

   ![Secure Score Overview with Planned 1 under Actions to review and the history entry highlighted](./media/lab5-t5s6.png)

## Task 6: Classify the Lab VM as a Critical Asset

In this task, you will classify the lab VM as a critical asset, so that Defender ranks its exposure, its recommendations and any attack path to it higher. For Fabrikam, a depot device that stops means trucks that do not leave the depot.

1. In the Defender portal, select **Setup & configuration** > **Settings (1)**.

   ![Defender menu with Setup and configuration expanded and Settings highlighted](./media/lab5-t6s1.png)

1. On **Settings**, select **Microsoft Defender XDR (1)**.

   ![Settings page with Microsoft Defender XDR highlighted](./media/lab5-t6s1x.png)

1. Under **Rules**, select **Critical asset management (1)**.

   ![Microsoft Defender XDR settings with Critical asset management highlighted under Rules](./media/lab5-t6s1b.png)

   > **Note:** You can also reach this page from the **Classify critical assets** card in **Assets** > **Devices**.

1. Review the predefined classifications. For each, the list shows whether the classification is on, the number of assets, and the criticality level. The lab tenant has only one onboarded device, so most predefined classifications show no assets.

   ![Predefined classifications with their status, asset counts and criticality levels](./media/lab5-t6s2.png)

1. Select **Create a new classification (1)**.

   ![Critical asset management with Create a new classification highlighted](./media/lab5-t6s3.png)

1. On **Create a critical asset classification**, enter the following values:

   - **Name (1):** `FAB - Depot critical devices`
   - **Description (2):** `Fabrikam depot devices that keep trucks moving. Managed by Contoso MSS.`
   - **Query builder (3):** keep **Device**.
   - **Filter (4):** select **Select a filter** > **Device Name**, select the operator **equals**, select **Any**, enter the lab VM's computer name from Lab 1, Task 4, and select **Apply**.

   Then select **Next (5)**.

   ![Create a critical asset classification page with the name, description, Device, the Device Name filter and the Next button highlighted](./media/lab5-t6s4.png)

1. On **Preview assets**, check that the lab VM is the only asset listed **(1)**, and then select **Next (2)**.

   ![Preview assets page with the lab VM and the Next button highlighted](./media/lab5-t6s5.png)

   > **Note:** If the preview shows no assets, select **Back** and check the computer name.

1. On **Assign a criticality level**, select **High - tier 1 (1)**, and then select **Next**. Fabrikam reserves **Very high - tier 0** for systems whose loss stops the whole business, such as identity systems.

   ![Assign a criticality level page with High - tier 1 highlighted](./media/lab5-t6s6.png)

1. On **Review and finish**, check the values, and then select **Submit (1)**. When **Classification created!** appears, select **Done**.

   ![Review and finish page with the Submit button highlighted](./media/lab5-t6s6b.png)

1. On **Critical asset management**, collapse **Predefined classifications**. Under **Custom**, confirm that **FAB - Depot critical devices (1)** is listed with the status **On** and the criticality level **High**.

   ![Custom classifications with FAB - Depot critical devices highlighted](./media/lab5-t6s7.png)

   > **Note:** Classification can take some time to apply, so the **Assets** column can show **Calculating** at first. Continue with Task 7. You check the lab VM's criticality level in Task 8.

   > **Note:** This classification is different from the device tag `FAB-Depot-Critical` that you create in Lab 6, Task 5. The criticality level changes how Defender prioritizes risk: it feeds the exposure score, the recommendations, the attack paths and the crown on the attack surface map. The tag is a label that scopes policies: in Lab 6, Task 5, it keeps the lab VM out of automatic vulnerability shielding. Both use a rule on the device name, so new depot devices that follow the same naming are covered automatically.

## Task 7: Explore the Lab VM on the Attack Surface Map

In this task, you will view the lab VM on the attack surface map, see what it connects to, and check whether any attack path leads to it. This shows the CISO the route an attacker would take, not just the list of weaknesses.

1. Select **Assets** > **Devices**, and select the lab VM. At the top of the device page, select **View in map (1)**. The attack surface map opens in a new browser tab and focuses on the lab VM.

   ![Lab VM device page with the View in map button highlighted](./media/lab5-t7s1.png)

   > **Note:** Do not select any other action on the device page.

1. On the map, find the lab VM **(1)** and the node that it connects to. Point to the nodes and the connector to see what they are.

   ![Attack surface map with the lab VM node highlighted](./media/lab5-t7s2.png)

1. Select the lab VM's icon **(1)** to open the side panel. Review **General**, and then select **Top Vulnerabilities (2)**. If you wrote down a CVE in Task 1, check whether it is listed.

   **Expected Output:** A small map with the lab VM and the node that discovered it. The side panel lists the lab VM's vulnerabilities, the most severe first. After the classification from Task 6 has applied, a crown on the lab VM shows that it is a critical asset.

   ![Attack surface map with the lab VM selected and the side panel open on Top Vulnerabilities](./media/lab5-t7s3.png)

1. Return to the Defender portal tab. Select **Exposure management** > **Attack surface** > **Attack paths (1)**, and review the page **(2)**.

   **Expected Output:** **Want to see your attack paths? Let's get started.**, or a list of attack paths with a **Choke points** tab. Attack paths need several connected assets, such as devices that share accounts or cloud resources with permissions, and Fabrikam's lab tenant has one onboarded device. After you define critical assets, as you did in Task 6, Defender can take up to 12 hours to detect attack paths, so an empty page in this lab is expected.

   ![Attack paths page with the Attack paths menu item and the get started message highlighted](./media/lab5-t7s4.png)

1. If an attack path is listed, select it and review its entry point, its target and the recommendations that break it. Write down one recommendation for the CISO.

## Task 8: Review an Exposure Management Initiative for the CISO

In this task, you will review the Identity Security initiative, set a target score with Fabrikam, and choose one action from its metrics. Void Blizzard gets in with stolen credentials and password spraying, so identity is where Fabrikam's exposure to it shows. An initiative gives the CISO one score to track week over week.

1. Select **Exposure management** > **Initiatives (1)**.

   ![Defender menu with Exposure management and Initiatives highlighted](./media/lab5-t8s1.png)

   > **Note:** In some tenants, **Initiatives** is under **Exposure management** > **Exposure insights**. Do not open **Codename MDASH - Agentic code scanner** now. You check it in Lab 6, Task 4.

1. On the **Domain initiatives** tab, enter `Identity Security` in the search box **(1)**, and then select **Identity Security (2)**.

   ![Domain initiatives tab with the search box and the Identity Security initiative highlighted](./media/lab5-t8s1b.png)

   > **Note:** **Endpoint Security** shows **No data available** in Fabrikam's lab tenant and asks for more data, such as defined critical devices. That is why this task uses **Identity Security**.

1. In the side panel, select **Open initiative page (1)**.

   ![Identity Security side panel with the Open initiative page button highlighted](./media/lab5-t8s2a.png)

1. Write down the current score of the initiative **(1)** and its target score. Then select the **More options** menu **(2)**, and select **Set target score**.

   ![Identity Security initiative page with the current score and the More options menu highlighted](./media/lab5-t8s2.png)

1. In **Set initiative target score**, enter `80` in **Target score (1)**, and then select **Apply (2)**. This is the level that Contoso MSS and the CISO agree to report against.

   ![Set initiative target score pane with the target score 80 and the Apply button highlighted](./media/lab5-t8s3.png)

1. In **You are about to change your target score**, select **OK (1)**. The page now shows **Your target score: 80%**.

   ![Confirmation dialog with the OK button highlighted](./media/lab5-t8s3c.png)

1. Select the **Security metrics (1)** tab, and then select **Missing best practices to ensure effective password hygiene (2)**, the metric closest to how Void Blizzard gets in.

   ![Security metrics tab with the password hygiene metric highlighted](./media/lab5-t8s4a.png)

   > **Note:** Do not select **Edit metric**. Changing a metric's weight, or setting it to **Risk accepted**, changes how the initiative is scored for the whole tenant.

1. In the side panel, review the **Description**, the **Progress (1)** (0 is high exposure, 100 is no exposure) and the **Microsoft Secure Score points left to achieve (2)**.

   ![Metric side panel with Progress and Microsoft Secure Score points left to achieve highlighted](./media/lab5-t8s4.png)

1. Select the **Security recommendations (1)** tab of the metric. Choose one recommendation that improves the metric, for example **Ensure 'Phishing-resistant MFA' (2)**, and write it down as this week's identity action for the CISO.

   **Expected Output:** A list of recommendations with their score impact, points achieved and product, such as **Entra ID** and **Defender for Identity**. A link icon marks a recommendation whose product is not connected in the lab tenant.

   ![Metric security recommendations tab with a phishing-resistant MFA recommendation highlighted](./media/lab5-t8s5.png)

1. Select **Assets** > **Devices (1)**.

   ![Defender menu with Assets expanded and Devices highlighted](./media/lab5-t8s6a.png)

1. On the **Device inventory** page, check that **Critical assets (1)** counts the lab VM and that its **Criticality level (2)** shows **High** from the `FAB - Depot critical devices` classification that you created in Task 6.

   ![Device Inventory with the Critical assets count and the lab VM criticality level High highlighted](./media/lab5-t8s6.png)

   > **Note:** If the column is still empty, the classification has not applied yet. Open **Critical asset management** again and check the **Assets** column of `FAB - Depot critical devices`. If it still shows **Calculating** when you start Lab 6, contact CloudLabs support at cloudlabs-support@spektrasystems.com.

## Review

In this lab, you completed the following:

- Reviewed the lab VM's risk level, exposure level, software inventory and discovered vulnerabilities, and checked the emerging threat from Lab 4 against it.
- Prioritized the lab VM's security recommendations by their exposed devices, threat insights and impact.
- Requested remediation of the top recommendation with a High priority, a one-week due date and the note `FAB-001`, and tracked it on the **Remediation** page.
- Created a time-limited exception with the justification **Planned remediation (grace)** for a recommendation that Fabrikam defers.
- Set the Void Blizzard recommended action to **Planned** in Secure Score and reviewed the planned score.
- Classified the lab VM as a High criticality asset with the custom classification **FAB - Depot critical devices**.
- Explored the lab VM on the attack surface map and checked whether any attack path leads to it.
- Reviewed the Identity Security initiative, set a target score of 80 percent, and chose one identity action from its metrics.

You can now tell the Fabrikam CISO which weaknesses on Fabrikam's devices an attacker would use first, which fix is due this week and who owns it, what Fabrikam deferred and until when, and which initiative score Contoso MSS will report each week.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![Next button](./media/502.png)

## You have successfully completed the lab
