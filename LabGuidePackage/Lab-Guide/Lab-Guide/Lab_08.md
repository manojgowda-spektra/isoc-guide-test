# Lab 8 - ISOC as the foundation for agentic security

### Estimated Duration: 20 Minutes

## Overview

See how ISOC signals feed agentic operations and agentic code security.

> **Note:** This lab is mostly a walkthrough. Microsoft Perception is generally available, but some of its agents and the option to start agentic playbooks from Defender pages are in preview. Codename MDASH and vulnerability shielding are in preview. Each feature must be set up or approved for a tenant. If a feature is not enabled in your lab tenant, read that task as a walkthrough. You do not need access to any of them to complete the lab.

## Lab Objectives

In this lab, you will perform the following:

- Task 1: Explore how ISOC enables agentic security operations
- Task 2: Review Microsoft Perception: red, blue and green team agents on ISOC signals and cases
- Task 3: Review how an agentic playbook runs from an incident case (preview)
- Task 4: Walk through Codename MDASH: AI-driven code vulnerability
- Task 5: Review vulnerability shielding (preview)
- Task 6: Review preview status and access

## Prerequisites

- Access to the Microsoft Defender portal with your lab account.
- For Task 3 (walkthrough): Microsoft Perception set up in the tenant with the **Attack Investigation Agent** enabled, and run access to that agent.

## Task 1: Explore How ISOC Enables Agentic Security Operations

In this task, you will explore how ISOC enables agentic security operations.

1. Go to <https://security.microsoft.com> and sign in with your lab credentials:

   - **Email:** <inject key="AzureAdUserEmail"></inject>
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. Go to **Cases** and select the **Incident** tab. This is the ISOC signal source that agents read. Incident cases are the recommended way to manage incidents. The legacy incident pages are still available from **Switch back to incidents**.

1. Select any incident and review its alerts, entities and evidence.

1. Read how Microsoft describes ISOC in Microsoft Defender: it brings SIEM and threat protection together on one foundation. ISOC core capabilities are generally available. The full breadth of SIEM capabilities, including up to 90 days of included retention for Defender data, is in preview. Signals and sensors give awareness, context turns signals into understanding, and actuators turn insights into protective action. Agents help analysts investigate, reason and act with the same context and controls that analysts already use.

1. Write down which parts of the incident page an agent would use as input (alerts, entities, evidence, and the incident ID).

Learn more: [Reimagining the SOC for the agentic era in Microsoft Defender](https://www.microsoft.com/en-us/security/blog/2026/09/23/reimagining-the-soc-for-the-agentic-era-in-microsoft-defender/) and [Security for the agentic era, powered by Microsoft Perception](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/)

## Task 2: Review Microsoft Perception: Red, Blue and Green Team Agents on ISOC Signals and Cases

In this task, you will review the Microsoft Perception red, blue and green team agents and how they use ISOC signals and cases.

1. Read what Microsoft Perception is. It is a multi-agent security system with three agent categories:

   | Category | Role | Agents |
   | --- | --- | --- |
   | Red team | Find and expose gaps | Recon Agent, Web App Pen Test Agent (preview) |
   | Blue team | Detect, triage and investigate | Triage Agent, Threat Intelligence Agent, Attack Investigation Agent, Detection Authoring Agent |
   | Green team | Remediate and harden | Posture Prioritization Agent, Risk Reduction Agent (preview), Identity Risk Reduction Agent |

   > **Note:** Perception agents are not the Security Copilot agents you used in Lab 7. The Perception **Triage Agent** (called the Alert Triage Agent in Microsoft announcements) is different from the Security Copilot **Security Alert Triage Agent**, and the Perception **Threat Intelligence Agent** is different from the Security Copilot **Threat Intelligence Briefing Agent**. Perception is billed pay as you go. Security Copilot agents use Security Compute Units.

1. Read how the agents work together. A playbook gives a team of agents a set of objectives. Agents pause and ask for your approval before high-impact actions.

1. Review how Perception connects to ISOC signals and cases. You can start an agentic session from **Cases**, **Incidents**, **Alerts** and **Threat Intelligence Articles**, with the item as the playbook input. Starting playbooks from these Defender pages is in preview.

1. In the Defender portal, select **Show navigation** if the menu is collapsed, and then select **Perception (1)** in the left navigation menu.

   ![](./media/L08-E1-T2-04-menu-perception.png)

1. Review what the page shows. Perception has these sections: **New Chat**, **Sessions**, **Agents**, **Playbooks** and **Insights**. If Perception is set up, select **Agents** and review the **Agents in use** list. If the page says **Ask your administrator to set up Perception (1)**, Perception is available but not set up; read the rest of this task as a walkthrough. Setup needs the Security Administrator role, pay-as-you-go billing and Microsoft Defender unified role-based access control (RBAC) turned on for at least one workload.

   ![](./media/L08-E1-T2-05-perception-not-set-up.png)

   > **Note:** If the menu has no **Perception** item, the tenant does not meet the access requirement. Perception appears only when the tenant has at least one Microsoft Defender P2 workload, such as Microsoft Defender for Endpoint P2. If you see **Get Perception ready for your team** with a **Set up Perception** button, do not select it. Setup includes turning on pay-as-you-go billing for the tenant.

Learn more: [What is Microsoft Perception?](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-overview) and [Get started with Microsoft Perception](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-get-started)

## Task 3: Review How an Agentic Playbook Runs from an Incident Case (Preview)

In this task, you will review how an agentic playbook runs from an incident case. You read it as a walkthrough.

> **Note:** This task is a walkthrough. Starting agentic playbooks from Defender pages is in preview, and it needs Perception set up with the playbook's agents enabled. Agentic playbooks are managed by Microsoft. The menu shows only agentic playbooks that accept an incident as input and whose agents are all set up and enabled, such as **Investigate attack**. If no playbook qualifies, the **Run Agentic Playbook** button does not appear.

1. In the Defender portal, go to **Cases** and select the **Incident** tab.

1. Select an incident case to open its detail page.

1. Find the **Run Agentic Playbook** button near the top of the page. You may need to select the three dots to see more actions. In a tenant without Perception, the three-dots menu shows **Merge cases**, **Run playbook**, **Ask Defender Experts**, **Export case as PDF** and **Report case inaccuracy**, and no agentic option. Read the steps below as a walkthrough.

1. Select **Run Agentic Playbook**. A menu lists the agentic playbooks that accept an incident as input.

1. Select **Investigate attack**, which uses the Attack Investigation Agent, and then select **Start session**.

1. In Perception, open the **Sessions** list. The new session shows the status **In progress**.

1. If the agent asks for approval, review the proposed action and select **Approve** or **Reject**.

1. Return to the incident detail page and find the linked agentic session.

Learn more: [Run playbooks from incidents and threat intelligence](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-integration-scenarios) and [Work with playbooks in Perception](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-playbooks)

## Task 4: Walk Through Codename MDASH: AI-Driven Code Vulnerability

In this task, you will walk through Codename MDASH, the agentic code scanner in Microsoft Defender.

> **Note:** Codename MDASH is in preview. Access needs a plan that provides access to Microsoft Defender XDR and approval from Microsoft, and the organization accepts the MDASH terms during onboarding. This is a walkthrough only.

1. Read what MDASH is: an agentic code scanner in Microsoft Defender that uses a multi-model agentic AI system to find vulnerabilities in source code.

1. Review the four pipeline stages: **Prepare** (rank files by risk), **Scan** (more than 100 specialized agents), **Validate** (agents argue for and against each finding) and **Dedup** (merge duplicates).

1. Note what it does not do. It works on source code, not compiled binaries or JAR files. It is read-only: it does not change the environment, apply fixes or open pull requests. The **defender fix** command in the Defender CLI can propose code changes, and developers must review them.

1. Review how it connects to Defender. Findings are published to Microsoft Security Exposure Management for tracking and triage, and are delivered as SARIF and an HTML view with remediation guidance. You review them in the Defender portal in **Exposure management** > **Initiatives** > **Codename MDASH - Agentic code scanner**.

1. Review what onboarding needs: the Global Administrator or Security Administrator role, and an Azure subscription with a dedicated Microsoft Foundry resource where the required models are deployed. Scans run through GitHub or Azure DevOps connectors, or locally with the Defender CLI.

1. Note that the preview limits repository size and the number of concurrent scans. Check the Codename MDASH FAQ for the current limits.

1. Review a finished scan result if one is available in your tenant.

Learn more: [Codename MDASH overview](https://learn.microsoft.com/en-us/security-exposure-management/ai-code-security-overview), [Getting started with Codename MDASH](https://learn.microsoft.com/en-us/security-exposure-management/ai-code-security-onboarding) and [Codename MDASH FAQ](https://learn.microsoft.com/en-us/security-exposure-management/codename-mdash-faq)

## Task 5: Review Vulnerability Shielding (Preview)

In this task, you will review vulnerability shielding (preview).

> **Note:** Vulnerability shielding is in public preview. It is available to Microsoft Perception customers at no additional cost during the preview.

1. Read what it is: targeted, temporary compensating controls that block a specific exploit path on a vulnerable server until a patch is deployed. It does not remove the vulnerability or replace patching.

1. Review the two ways Defender protects vulnerable assets. Before an attack, the **Risk Reduction Agent** in Microsoft Perception proposes a shielding plan, and nothing is enforced until you approve it. During an active attack, automatic attack disruption and predictive shielding contain compromised assets and restrict likely next targets.

1. Note the preview scope: server-side remote code execution (RCE) vulnerabilities on Windows Server devices onboarded to Microsoft Defender for Endpoint, up to 100 devices per tenant.

1. Review how a plan is created: **Perception** > **Playbooks** > **Reduce exposure risk** > **New session** > **Apply vulnerability shielding to devices with critical CVEs**. The agent uses up to 180 days of process and network activity to build the plan. Approving a plan needs the **Approve hard actions** permission.

1. Review where to see status: applied shielding actions are listed in **Action center**, where you can undo them. Shields are removed automatically when the patch is installed.

1. Note that you exclude critical devices from shielding with a device tag: in **Settings** > **Microsoft Defender XDR** > **Automated response** > **Devices**, open the **Policy application** tab and create a rule for **Application Exposure Shielding**, **Critical Asset Shielding**, or both.

Learn more: [Routine-time vulnerability shielding in Microsoft Defender (preview)](https://learn.microsoft.com/en-us/security/agentic-security/routine-time-vulnerability-shielding)

## Task 6: Review Preview Status and Access

In this task, you will review the status and access requirements of each capability in this lab.

1. Review the status and access requirements for each capability:

   | Capability | Status | What a tenant needs | Where to look in the Defender portal |
   | --- | --- | --- | --- |
   | ISOC in Microsoft Defender | Core capabilities generally available; full SIEM capabilities in preview | Microsoft Defender Suite, Microsoft 365 E5 or Microsoft 365 E7 | **Cases** |
   | Microsoft Perception | Generally available; some agents, such as the Web App Pen Test Agent and the Risk Reduction Agent, in preview | At least one Microsoft Defender P2 workload; Security Administrator to set it up; pay-as-you-go billing | **Perception** |
   | Run agentic playbooks from cases, incidents, alerts and threat intelligence articles | Preview | Perception set up, the playbook's agents enabled, and run access | **Run Agentic Playbook** on an incident case |
   | Codename MDASH | Preview; Microsoft approval required | A plan that provides access to Microsoft Defender XDR, accepted MDASH terms, and a Microsoft Foundry resource with the required models | **Exposure management** > **Initiatives** > **Codename MDASH - Agentic code scanner** |
   | Vulnerability shielding | Public preview; no additional cost for Perception customers during the preview | Perception with the Risk Reduction Agent set up; Windows Server devices onboarded to Microsoft Defender for Endpoint | **Perception** > **Playbooks** > **Reduce exposure risk**; **Action center** |

1. In the Defender portal, select **Perception**. Note whether Perception opens or the page says **Ask your administrator to set up Perception**.

1. Go to **Exposure management** > **Initiatives** and note whether the **Codename MDASH - Agentic code scanner** initiative is listed. This initiative is where an approved tenant starts MDASH onboarding and reviews scan findings.

1. For each capability, write one sentence on what you would confirm with Microsoft or the customer (license, approval, billing, roles) before you offer it as part of a managed service.

## Summary

In this lab, you saw how ISOC incidents, alerts and cases give agents the context they need. You reviewed the Microsoft Perception red, blue and green team agents and how to start an agentic playbook from an incident. You walked through Codename MDASH and vulnerability shielding, and reviewed the status and access requirements of each capability. You did not create any resources in this lab.

## You have successfully completed the lab
