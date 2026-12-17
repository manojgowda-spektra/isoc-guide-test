# Lab 5 - Threat intelligence

### Estimated Duration: 20 Minutes

## Overview

Use threat intelligence to investigate and query.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Review the Threat intelligence overview and the Threat Intelligence Briefing Agent summary
- Task 2: Investigate with Intel explorer
- Task 3: Read a threat analytics report
- Task 4: Query threat intelligence
- Task 5: Review zero-day and emerging threat intelligence

## Task 1: Review the Threat Intelligence Overview and the Threat Intelligence Briefing Agent Summary

In this task, you will review the Threat intelligence overview and the Threat Intelligence Briefing Agent summary.

1. Open a browser window and go to `https://security.microsoft.com`.

1. Sign in with the following values:

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. In the left navigation menu, select **Threat intelligence**, and then select **Overview**.

1. Review the threats most relevant to your organization: high-impact threats (1), latest threats (2), highest exposure threats (3), and threat articles (4).

   ![](./media/L05-E1-T1-02-ti-overview-threat-articles.png)

1. Find the **Executive summary by Threat Intelligence Briefing Agent** card **(1)** on the **Overview** page. Once the agent is set up, the card shows an executive summary of the threats most relevant to your organization. Read the summary if it is shown. If the card shows **No access**, as in the screenshot, the agent is not set up for your account. Do not set it up here. You use the agent in Lab 7.

   ![](./media/L05-E1-T1-01-ti-overview-briefing-agent.png)

1. Find the card that lists new emerging threats on the right of the page, and note that each emerging threat has an **Emerging** tag.

1. In the **Threat articles** card, select **View all threats (1)**.

   ![](./media/L05-E1-T1-03-view-all-threats-link.png)

1. The **Threat intelligence explorer** opens on the **Campaigns (1)** tab with the full list. If a **Threat intelligence in one place** pane opens on the right, close it.

   ![](./media/L05-E1-T1-04-explorer-campaigns-list.png)

## Task 2: Investigate with Intel Explorer

In this task, you will investigate with Intel explorer.

1. In the Microsoft Defender portal, select **Threat intelligence**, and then select **Intel explorer**. The page is titled **Threat intelligence explorer**.

1. In the search box (1), enter `Void Blizzard` and press **Enter**. You can also enter a vulnerability ID, a public IP address or a domain. If you use a defanged value such as `contoso[.]com`, remove the brackets first.

   ![](./media/L05-E1-T2-01-explorer-search-typed.png)

   > **Note:** Do not open suspicious indicators in a web browser. Search for them only in Intel explorer.

1. Review the tabs (1) and their counts: **Campaigns**, **Indicators**, **Attack patterns**, **Identities**, **Threat actors**, **Tools**, **Vulnerabilities** and **Reports**. Select a tab to see its results.

   ![](./media/L05-E1-T2-02-explorer-results-tabs.png)

1. To narrow the results, use the **Targeted industries** and **Targeted regions** filters, or **Add filter** for more attributes.

1. On the **Campaigns** tab, select **Activity Profile: Void Blizzard impersonates Microsoft in credential phishing campaign**. The threat report opens.

   > **Note:** If this report is not listed, open **Actor Profile: Void Blizzard**, or any campaign on the **Campaigns** tab, and use it for the rest of this task and Task 3.

## Task 3: Read a Threat Analytics Report

In this task, you will read a threat analytics report.

1. Continue in the threat report you opened in Task 2. If you closed it, search for `Void Blizzard` in **Intel explorer** again and open the same report.

1. On the **Overview (1)** tab, review the analyst report summary, the targets, and the **Related intelligence** list on the left.

   ![](./media/L05-E1-T3-01-report-overview.png)

1. Scroll down and review the cards for **Related cases**, **Alerts over time**, **Recommended actions** and **Impacted assets**, and the **MITRE attack techniques** table.

1. Select the **Analyst report (1)** tab and read the attack chain and the recommendations.

   ![](./media/L05-E1-T3-02-report-analyst-report.png)

1. Select the **Related cases (1)** tab and note whether any cases are linked to this threat. In this tenant the list shows **No incident cases found**.

   ![](./media/L05-E1-T3-03-report-related-cases.png)

1. Select the **Impacted assets (1)** tab and note the devices, users, mailboxes, apps and cloud resources. In this tenant every chart shows **No data available**.

   ![](./media/L05-E1-T3-04-report-impacted-assets.png)

1. Select the **Endpoints exposure (1)** tab and read the message. In this tenant the tab shows **Unlock Full Threat Analytics**, because endpoint exposure needs Microsoft Defender Vulnerability Management data from onboarded devices.

   ![](./media/L05-E1-T3-05-report-endpoints-exposure.png)

1. Select the **Recommended actions (1)** tab and note the actions, their points and their status. In this tenant the list includes actions such as **Create Safe Links policies for email messages** with the status **To address**.

   ![](./media/L05-E1-T3-06-report-recommended-actions.png)

1. Select the **Indicators (Preview) (1)** tab. In this tenant the list is empty (**No data available**). The tab lists indicators of compromise only for verified tenants, and only when Microsoft has published indicators for the threat. If you see **Complete Verification**, the tenant is not verified. Do not submit verification in the lab.

   ![](./media/L05-E1-T3-07-report-indicators.png)

## Task 4: Query Threat Intelligence

In this task, you will query Microsoft built-in threat intelligence and the Microsoft Sentinel threat intelligence tables in advanced hunting.

1. In the Microsoft Defender portal, select **Investigation & response** > **Advanced hunting**. You can also select **Advanced hunting** in the left rail. If the **Try out guided hunting** dialog opens, select **Not now**.

1. In the query editor, enter the following query. It lists active Microsoft built-in threat intelligence indicators, which need no connector.

   ```kusto
   ThreatIntelEntities
   | where IsActive == true and Revoked == false
   | project Modified, ObservableKey, ObservableValue, Confidence, ValidUntil
   | take 20
   ```

1. Select **Run query**. If a **Full screen is available** tip appears, select **Done**.

1. Review the results. Each row is an indicator from Microsoft threat intelligence. `ObservableKey` shows the kind of observable, such as a domain name or an IP address, `ObservableValue` shows its value, and `Confidence` is a score from 0 to 100. Do not open the indicator values in a web browser.

1. Replace the query with the following query. It lists the latest version of each indicator ingested in the last 14 days, and keeps only indicators that are not deleted. `ThreatIntelIndicators` and `ThreatIntelObjects` hold threat intelligence that Microsoft Sentinel connectors ingest into the workspace.

   ```kusto
   ThreatIntelIndicators
   | where TimeGenerated > ago(14d)
   | summarize arg_max(TimeGenerated, *) by Id
   | where IsDeleted == false
   | project TimeGenerated, ObservableKey, ObservableValue, Confidence, ValidUntil
   | take 20
   ```

1. Select **Run query (1)**.

   ![](./media/L05-E2-T1-01-hunting-indicators-query.png)

1. Review the results. The query returns no results, because no threat intelligence connector is set up in this tenant. Note this and continue.

1. Replace the query with the following query. It lists threat actor objects.

   ```kusto
   ThreatIntelObjects
   | where TimeGenerated > ago(14d)
   | where StixType == 'threat-actor'
   | extend ThreatActorName = tostring(Data.name)
   | summarize arg_max(TimeGenerated, *) by Id
   | where IsDeleted == false
   | project ThreatActorName
   | take 20
   ```

1. Select **Run query (1)**. This query also returns 0 rows. Compare this with the first query: Microsoft built-in threat intelligence is in `ThreatIntelEntities` and needs no connector, while `ThreatIntelIndicators` and `ThreatIntelObjects` fill only when a connector ingests threat intelligence into the workspace.

   ![](./media/L05-E2-T1-02-hunting-threat-actors-query.png)

Learn more: [Query threat intelligence in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/query-threat-intelligence)

## Task 5: Review Zero-Day and Emerging Threat Intelligence

In this task, you will review zero-day and emerging threat intelligence, and check whether a vulnerability affects your environment.

1. In the Microsoft Defender portal, select **Threat intelligence** > **Overview**.

1. In the card that lists new emerging threats, select a threat that has both the **Emerging** and **CVE** tags. If no threat has a **CVE** tag, select the first threat. The threat report opens with the **Emerging** tag.

1. On the **Overview (1)** tab, read how the threat is described.

1. Select **Related cases (2)** to see whether the report shows evidence of impact in your environment.

   ![](./media/L05-E2-T2-01-emerging-threat-report.png)

1. Select the **Analyst report** tab. Note the CVE IDs, whether attackers exploited the vulnerability before a patch was available (a zero-day), and the recommended mitigations.

1. Select **Threat intelligence** > **Intel explorer**, and search for one of the CVE IDs. If the report lists no CVE ID, skip this step and the next one.

1. Select the **Vulnerabilities** tab, and open the vulnerability profile for the CVE.

1. Go to **Exposure management** > **Vulnerability management** > **Overview**. The **Vulnerability management (1)** dashboard opens with an **Endpoint** tab and a **Cloud (2)** tab. In this tenant the **Endpoint** tab shows an exposure score of 0/100 and **No data**.

1. Select the **Cloud (2)** tab. It shows the message **Monitor your cloud security in Defender (3)**, because no cloud environments and no endpoint devices are connected, so the dashboard has no vulnerability data to show.

   ![](./media/L05-E2-T2-02-vulnerability-management-overview.png)

1. Select **Vulnerabilities** under **Vulnerability management** and note that it shows the same message. In a tenant with onboarded devices, this page lists the CVEs your devices are exposed to, with the number of exposed devices for each CVE.

## Summary

In this lab, you reviewed the Threat intelligence overview and the Threat Intelligence Briefing Agent card, investigated a campaign in Intel explorer, read a threat analytics report, queried built-in and connector-based threat intelligence with advanced hunting, and reviewed zero-day and emerging threat intelligence and the vulnerability view.

## Now, click **Next >>** in the lower-right corner to move on to the next page.

![](./media/502.png)

## You have successfully completed the lab
