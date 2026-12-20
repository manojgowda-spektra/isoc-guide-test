# Build a Managed Security Practice: ISOC + Multitenancy + Security Copilot

### Overall Estimated Duration: 7 Hours 10 Minutes

#### Last Updated: 20th December 2026.

## Overview

In this hands-on lab, you are a security analyst at **Contoso Managed Security Services (Contoso MSS)**, a managed security service provider. Contoso MSS has just signed **Fabrikam Logistics**: 2,400 employees, 14 regional depots, Microsoft 365 E5 and one Azure subscription for its depot systems. Fabrikam receives 1,100 alerts a month, closes 62% of them without investigation and takes 9 hours on average to acknowledge one. Contoso MSS takes over Fabrikam's 24x7 monitoring next Monday, without a separate SIEM, and has promised to resolve high severity cases within 4 hours.

You work in Fabrikam's tenant with the access Fabrikam granted. Across six connected hands-on labs, you onboard Fabrikam to the Integrated Security Operations Center (ISOC) in Microsoft Defender, bring in its Azure activity, detect and automatically enrich a simulated attack, work the resulting cases to the SLA, tune detections and respond on Fabrikam's devices, hunt for a threat actor that targets transportation companies, reduce Fabrikam's exposure, and then scale the service with Microsoft Security Copilot, its agents and Microsoft Perception. Each lab uses what you built in the previous one.

## Objectives

In this lab, you will:

- Onboard a device to Microsoft Defender for Endpoint, create an ISOC workspace and run a safe detection test.
- Connect Azure Activity data, create a detection rule and add UEBA to the Microsoft 365 E5 data.
- Simulate an attack in Azure and respond automatically with an automation rule and a playbook generated from natural language.
- Work incident and generic cases against an SLA policy, and build a customer report workbook.
- Tune a detection with a watchlist, create a custom detection with an automatic response, and use live response on a device.
- Hunt for a threat actor with Intel explorer, threat analytics and threat intelligence queries, and turn an attacker's IP address into a custom indicator.
- Prioritize vulnerabilities, request remediation, classify critical assets and review attack paths and initiatives.
- Investigate incidents with Security Copilot and its agents, and run Microsoft Perception agents and an agentic playbook on the same cases.

## Pre-requisites

Participants should have:

- Experience with security operations workflows, such as alerts, incidents and investigations.
- Familiarity with the Microsoft Defender portal and basic navigation in the Azure portal.
- Basic knowledge of Kusto Query Language (KQL).
- Awareness of how a managed security service provider delivers security services to customers.

## License Requirements

Your lab environment is already licensed for every task in this lab. To repeat these tasks in your own or a customer's tenant, use the following table to check what you need. **Microsoft 365 E5** is the base license; Microsoft Defender Suite and Microsoft 365 E7 are also eligible for ISOC.

| Lab and task | Capability used | Included in Microsoft 365 E5 | If not included, you also need |
| --- | --- | --- | --- |
| Lab 1, Tasks 1 to 5 | Device onboarding (Microsoft Defender for Endpoint) and the ISOC workspace | Yes | An Azure subscription for the workspace |
| Lab 1, Tasks 6 to 8 | Content hub, the Azure Activity data connector and an analytics rule | Yes | - |
| Lab 1, Task 9 | User and Entity Behavior Analytics (UEBA) | No | UEBA is an optional paid Microsoft Sentinel capability, billed to the Azure subscription |
| Lab 2, Tasks 1 to 5 | Network security group, integration profile, playbook and automation rule | Yes | - |
| Lab 2, Tasks 6 to 9 | Cases, case templates, SLA policies and workbooks | Yes | - |
| Lab 3, Tasks 1 to 4 | SOC optimization, watchlists and analytics rule tuning | Yes | - |
| Lab 3, Tasks 5 to 8 | Custom detection rules, automated response actions and live response | Yes | - |
| Lab 4, Tasks 1 to 4 | Threat intelligence, Intel explorer, threat analytics and the Threat Intelligence Briefing Agent | Yes | The agent uses Security Compute Units (SCUs) |
| Lab 4, Tasks 5 to 9 | Microsoft Security Copilot in Defender and Security Copilot agents | Yes, with an included SCU allowance | Provisioned or overage SCUs for more capacity |
| Lab 4, Task 10 | Custom threat intelligence indicators and a threat intelligence analytics rule | Yes | - |
| Lab 4, Task 11 | Security Copilot promptbooks | Yes, with an included SCU allowance | Provisioned or overage SCUs for more capacity |
| Lab 5, Tasks 1 to 5 | Microsoft Defender Vulnerability Management and Microsoft Secure Score | Yes (core capabilities) | - |
| Lab 5, Tasks 6 to 8 | Microsoft Security Exposure Management: critical assets, attack paths and initiatives | Yes | - |
| Lab 6, Tasks 1 to 3 | Microsoft Perception agents and agentic playbooks | Access: Yes | The Security Administrator role in Microsoft Entra ID (you assign it to your own account in Lab 6, Task 1), and pay-as-you-go billing on an Azure subscription |
| Lab 6, Tasks 4 and 5 | Codename MDASH and vulnerability shielding | No | Preview access |

> **Note:** License names and the features that they include change over time. Check current licensing with your Microsoft account team before you buy.

## Architecture

You sign in from the lab virtual machine to the Microsoft Defender portal in Fabrikam's tenant. The lab VM is onboarded to Defender for Endpoint, so its data is available in ISOC without a connector. The Azure Activity connector brings in changes to Fabrikam's depot network, where a detection rule catches a simulated attack and an automation rule runs a generated playbook. The resulting cases are worked to a 4-hour SLA and reported in a workbook. A watchlist tunes the detection, and a custom detection responds on the lab VM automatically. Threat intelligence is hunted against the same data, and exposure management shows which weaknesses on Fabrikam's devices to fix first. Security Copilot, its agents and Microsoft Perception then investigate the same cases.

## Architecture Diagram

![Architecture diagram: the analyst signs in from the lab VM, ISOC ingests Defender and Azure Activity data, detections and automation create enriched cases, and Security Copilot and Perception agents investigate them](./media/architecture-diagram.png)

## Explanation of Components

The architecture for this lab involves the following key components:

- **Contoso MSS analyst:** You, signed in with the provided email and Temporary Access Pass.

- **Windows Lab VM:** The virtual machine with Microsoft Edge that you use for every portal, and the device you onboard to Defender for Endpoint.

- **Microsoft Entra ID:** Authenticates you and holds the roles and app consent that the labs use.

- **Microsoft Defender portal:** The portal at security.microsoft.com where ISOC runs.

- **ISOC workspace:** Microsoft Sentinel on a Log Analytics workspace, created and managed from the Defender portal.

- **Depot network security group:** An Azure network security group where you simulate an attacker opening RDP to the internet.

- **Azure Activity connector:** Brings Fabrikam's Azure control plane changes into the workspace.

- **UEBA:** User and Entity Behavior Analytics, which builds behavior profiles from the Microsoft XDR data sources.

- **Analytics rule and automation rule:** Detect the network change and run a playbook when the alert is created.

- **Generated playbook:** A playbook generated from natural language, which comments on the alert through a Microsoft Graph integration profile.

- **Cases with SLA:** Incident and generic cases with a custom field, a custom status and a 4-hour SLA policy.

- **Workbook:** The Fabrikam weekly security report.

- **Watchlist and custom detection:** A watchlist of approved changes that tunes the depot rule, and a custom detection that scans the lab VM automatically.

- **Threat intelligence:** Intel explorer, threat analytics reports and threat intelligence tables in advanced hunting, plus a custom indicator for the attacker's IP address.

- **Exposure management:** Vulnerability recommendations, remediation requests, critical asset classification, attack paths and initiatives for Fabrikam's devices.

- **Security Copilot in Defender and its agents:** Incident summaries, script analysis, the query assistant, the Security Alert Triage Agent and the Threat Intelligence Briefing Agent.

- **Microsoft Perception:** Agents and agentic playbooks that work on ISOC alerts and cases.

- **Codename MDASH and vulnerability shielding:** Preview capabilities for AI-validated code scanning in Exposure management, and for temporary protection of vulnerable servers until they are patched.

## Accessing Your Lab Environment

Once you're ready to dive in, your virtual machine and **Guide** will be right at your fingertips within your web browser.

![Lab environment with the virtual machine and the Guide tab](./media/n10.png)

## Virtual Machine & Lab Guide

Your virtual machine is your workhorse throughout the workshop. The guide is your roadmap to success.

## Lab Guide Zoom In/Zoom Out

To adjust the zoom level for the environment page, click the **A↕ : 100%** icon located next to the timer in the lab environment.

![Zoom level options](./media/gs2.png)

## Exploring Your Lab Resources

To get a better understanding of your lab resources and credentials, navigate to the **Environment** tab.

![Environment tab](./media/gs3.png)

## Managing Your Virtual Machine

Feel free to **start, restart, or stop (2)** your virtual machine as needed from the **Resources (1)** tab. Your experience is in your hands!

![Resources tab with the virtual machine actions](./media/gs5.png)

## Utilizing the Split Window Feature

For convenience, you can open the lab guide in a separate window by selecting the **Split Window** button from the top right corner.

![Split Window button](./media/gs4.png)

## Resize the Virtual Machine View

Use the **slider (three vertical dots)** located between the **Virtual Machine** and the **Lab Guide** panes to adjust the display size, allowing you to customize the layout based on your preference.

![Slider between the virtual machine and the lab guide](./media/ss12.png)

## Support Contact

The CloudLabs support team is available 24/7, 365 days a year, via email and live chat to ensure seamless assistance at any time. We offer dedicated support channels tailored specifically for both learners and instructors, ensuring that all your needs are promptly and efficiently addressed.

Learner Support Contacts:

- Email Support: cloudlabs-support@spektrasystems.com
- Live Chat Support: https://cloudlabs.ai/labs-support

Click **Next >>** from the bottom right corner to embark on your Lab journey!

![Next button](./media/gs12.png)

### Happy Learning!!
