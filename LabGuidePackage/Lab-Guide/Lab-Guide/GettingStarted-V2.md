# Build a Managed Security Practice: ISOC + Multitenancy + Security Copilot

### Overall Estimated Duration: 4 Hours

#### Last Updated: 17th December 2026.

## Overview

In this hands-on lab, you will work as an analyst at a managed security service provider (MSSP). You will create an Integrated Security Operations Center (ISOC) workspace in Microsoft Defender, and extend it with a Content hub solution, a data connector, content deployed as code, and User and Entity Behavior Analytics (UEBA). You will automate response with an automation rule and a playbook generated from natural language, work incident and generic cases with a custom field, a custom status and an SLA policy, and build a workbook. You will investigate threats with Intel explorer, threat analytics reports and threat intelligence queries. You will then use multitenant management to operate across customer tenants, review how Microsoft Security Copilot and its agents scale analyst capacity, and explore how ISOC is the foundation for agentic security operations with Microsoft Perception, Codename MDASH and vulnerability shielding.

## Objectives

In this lab, you will:

- Understand ISOC capabilities, eligibility, and data ingestion and billing, and create an ISOC workspace.
- Extend ISOC with Content hub, data connectors, CI/CD content deployment and UEBA.
- Automate incident response with an analytics rule, an automation rule and a generated playbook.
- Manage incident and generic cases, configure a case template with an SLA policy, and create workbooks.
- Investigate threats with Intel explorer, threat analytics and threat intelligence queries.
- Operate across tenants with multitenant management, and review Security Copilot, its agents and agentic security operations.

## Pre-requisites

Participants should have:

- Basic understanding of security operations center (SOC) workflows, such as alerts, incidents and investigations.
- Familiarity with the Microsoft Defender portal and Microsoft Sentinel.
- Basic knowledge of Kusto Query Language (KQL).
- Awareness of how an MSSP delivers security services to multiple customer tenants.
- Familiarity with Microsoft Entra ID and Azure subscriptions.

## License Requirements

Your lab environment is already licensed for every task in this lab. To repeat these tasks in your own or a customer's tenant, use the following table to check what you need. **Microsoft 365 E5** is the base license; Microsoft Defender Suite and Microsoft 365 E7 are also eligible for ISOC.

| Lab and task | Capability used | Included in Microsoft 365 E5 | If not included, you also need |
| --- | --- | --- | --- |
| Lab 1, Tasks 1 to 6 | ISOC workspace (Microsoft Sentinel in the Microsoft Defender portal) | Yes | An Azure subscription for the workspace |
| Lab 2, Tasks 1 to 3 | Content hub, data connectors and Repositories (CI/CD) | Yes | An Azure DevOps organization with billing set up |
| Lab 2, Task 4 | User and Entity Behavior Analytics (UEBA) | No | UEBA is an optional paid Microsoft Sentinel capability, billed to the Azure subscription |
| Lab 3, Tasks 1 to 4 | Analytics rule, automation rule and playbook | Yes | - |
| Lab 4, Tasks 1 to 5 | Cases, case templates, SLA policies and workbooks | Yes | - |
| Lab 5, Tasks 1 to 5 | Threat intelligence, Intel explorer and threat analytics | Yes | Microsoft Defender for Endpoint with onboarded devices, to see the endpoint cards |
| Lab 6, Tasks 1 to 7 | Multitenant management | Yes | Delegated access (GDAP or Microsoft Entra B2B) to at least one customer tenant |
| Lab 7, Tasks 1 to 6 | Microsoft Security Copilot and Security Copilot agents | Yes, with an included SCU allowance | Without Microsoft 365 E5 or E7: provisioned (and optional overage) Security Compute Units (SCUs) |
| Lab 8, Tasks 1 to 6 | Microsoft Perception, Codename MDASH and vulnerability shielding | No | Microsoft Perception set up for the tenant, the Risk Reduction Agent for vulnerability shielding (public preview), and Microsoft approval for Codename MDASH |

> **Note:** License names and the features that they include change over time. Before you buy, check the current [ISOC overview](https://learn.microsoft.com/en-us/defender-xdr/isoc-overview), [Microsoft Sentinel pricing](https://azure.microsoft.com/pricing/details/microsoft-sentinel/) and [Microsoft Security Copilot](https://learn.microsoft.com/en-us/copilot/security/microsoft-security-copilot) pages.

## Architecture

This architecture shows how an MSSP analyst signs in from the lab virtual machine and creates an ISOC workspace in Microsoft Defender. The workspace ingests data through Content hub, data connectors and CI/CD, and powers UEBA, automation, cases, workbooks and threat intelligence. The MSSP then uses multitenant management to operate across customer tenants, and Security Copilot, Microsoft Perception and Codename MDASH to scale the practice with agents.

## Architecture Diagram

![](./media/architecture-diagram.png)

## Explanation of Components

The architecture for this lab involves the following key components:

- **MSSP Analyst:** The lab user who signs in with the provided email and Temporary Access Pass and performs every task.

- **Windows Lab VM:** The virtual machine with Microsoft Edge that you use to sign in to the portals.

- **Microsoft Entra ID:** Authenticates the lab user and holds the roles and app consent that the labs use.

- **Microsoft Defender portal:** The unified portal at security.microsoft.com where ISOC runs.

- **ISOC workspace:** Microsoft Sentinel on a Log Analytics workspace, created and managed from the Defender portal.

- **Content hub and data connectors:** Install solutions and connect data sources, such as Azure Activity, to the workspace.

- **Azure DevOps:** Hosts the repository that deploys analytics rules to the workspace through Repositories (CI/CD).

- **UEBA:** User and Entity Behavior Analytics, which builds behavior profiles from the Microsoft XDR data sources.

- **Analytics rule and automation rule:** Raise a test alert and run a response playbook when it fires.

- **Generated playbook:** A playbook generated from natural language, which calls Microsoft Graph through an integration profile.

- **Cases:** Incident and generic cases with a custom field, a custom status and an SLA policy.

- **Workbooks:** Interactive reports under Microsoft Sentinel > Threat management.

- **Threat intelligence:** Intel explorer, threat analytics reports and threat intelligence tables in advanced hunting.

- **Multitenant management:** The portal at mto.security.microsoft.com, where you manage incidents, cases, hunting and content across tenants.

- **Customer tenants:** Tenants that the MSSP manages through GDAP, Microsoft Entra B2B and governance relationships.

- **Security Copilot:** Generative AI for security, with SCU capacity and agents in the Defender portal.

- **Microsoft Perception:** Red, blue and green team agents that work on ISOC signals and cases.

- **Codename MDASH and vulnerability shielding:** Preview capabilities for AI-driven code vulnerability scanning and protecting unpatched devices.

## Accessing Your Lab Environment

Once you're ready to dive in, your virtual machine and **Guide** will be right at your fingertips within your web browser.

![](./media/n10.png)

## Virtual Machine & Lab Guide

Your virtual machine is your workhorse throughout the workshop. The guide is your roadmap to success.

## Lab Guide Zoom In/Zoom Out

To adjust the zoom level for the environment page, click the **A↕ : 100%** icon located next to the timer in the lab environment.

![](./media/gs2.png)

## Exploring Your Lab Resources

To get a better understanding of your lab resources and credentials, navigate to the **Environment** tab.

![](./media/gs3.png)

## Managing Your Virtual Machine

Feel free to **start, restart, or stop (2)** your virtual machine as needed from the **Resources (1)** tab. Your experience is in your hands!

![](./media/gs5.png)

## Utilizing the Split Window Feature

For convenience, you can open the lab guide in a separate window by selecting the **Split Window** button from the top right corner.

![](./media/gs4.png)

## Resize the Virtual Machine View

Use the **slider (three vertical dots)** located between the **Virtual Machine** and the **Lab Guide** panes to adjust the display size, allowing you to customize the layout based on your preference.

![](./media/ss12.png)

## Let's Get Started with the Microsoft Defender Portal

1. On your virtual machine, open **Microsoft Edge** and go to `https://security.microsoft.com`.

1. When prompted, sign in with the credentials from the **Environment** tab.

   - **Email:** <inject key="AzureAdUserEmail"></inject>

   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

1. If a **Save your password?** prompt appears, select **Not now**. When **Stay signed in?** appears, select **Yes**.

## Support Contact

The CloudLabs support team is available 24/7, 365 days a year, via email and live chat to ensure seamless assistance at any time. We offer dedicated support channels tailored specifically for both learners and instructors, ensuring that all your needs are promptly and efficiently addressed.

Learner Support Contacts:

- Email Support: cloudlabs-support@spektrasystems.com
- Live Chat Support: https://cloudlabs.ai/labs-support

Click **Next >>** from the bottom right corner to embark on your Lab journey!

![](./media/gs12.png)

### Happy Learning!!
