# Microsoft 365 Copilot Settings —  Baseline Configuration Guide

- **Document Version:** 1.7
- **Last Updated:** December 1, 2026
- **Source Reference:** Microsoft Learn — [Configure Microsoft Copilot settings in the Microsoft 365 admin center](https://learn.microsoft.com/copilot/implement/configure-copilot-admin-center)
- **Admin Role Required:** AI Administrator for supported Copilot controls; Global Reader for general view-only access. Linked services and individual settings can require different roles; see the setting-specific notes below.
- **Navigation:** Microsoft 365 admin center → Copilot → Settings → View all

**Changelog:**

- **v1.7** — Reviewed the December 1, 2026 View all screenshot: mapped all 39 entries and added 10 previously undocumented controls, plus a licensing-recommendations control found in Microsoft Learn but not visible in the screenshot. Corrected People Skills, Anthropic subprocessor, and Fabric default-state guidance; separated usage-billing discovery from spending-policy access and documented its replacement. Updated preview-model, admin-agent, and Teams policy behavior. Added the December 9 Anthropic access-change warning. Settings not visible in this screenshot remain documented without assuming they were retired.
- **v1.6** — Corrected 3 settings renamed by Microsoft since this guide was last reviewed against the live admin center ("View all" list, October 2026): [2.7](#27-business-applications-data-in-work-iq-available-to-copilot) "Dataverse Data Available in Microsoft 365 Copilot" → **Business Applications data in Work IQ available to Copilot** (also corrected its default state — confirmed via Microsoft Learn as **On for all users by default**, not off, which changes this from a "disabled, review before enabling" item to an "on today, review immediately" item); [2.8](#28-ai-providers-operating-as-independent-processors) "AI Providers for Other Large Language Models" → **AI providers operating as independent processors**; [2.9](#29-experimental-and-preview-ai-models) "AI Models in Preview" → **Experimental and preview AI models**. Also corrected [3.4](#34-agent-settings-new-sep-2026)'s "Allowed agent types" row to its actual name, **Agent and plugin access**, and expanded it to document the real control structure (separate Microsoft/your-org/external-publisher checkboxes, plus an "All external publishers" vs "Only certified external publishers" choice when external is allowed) — the prior entry didn't capture that external-publisher agents (e.g., third-party agent builders) default to **All external publishers**, not certified-only.
- **v1.5** — Added new [Section 3.4: Agent Settings](#34-agent-settings-new-sep-2026) documenting the dedicated Copilot → Agents → Settings page (Agent feedback sharing, Agent Management Rules, Allowed agent types, Policy template, Sharing, Tags, User access) — the actual configuration surface behind the Section 0.3 agent-access checklist items
- **v1.4** — Added new [Section 0: Optimize Tab Readiness Scorecard](#0-optimize-tab-readiness-scorecard) documenting the admin center's **Copilot → Optimize** guided checklist view (Deployment essentials, Data security, Workflow enablement, User experiences), which is a distinct surface from the View all settings catalog
- **v1.3** — Added 3 new settings found in September 2026 admin center review: Advanced package uploads (available Sept 25, 2026; default behavior locks in Oct 25, 2026 if not configured), Fabric data in Microsoft Copilot, Custom link for blocked Microsoft Copilot app
- **v1.2** — Added 7 new settings visible in July 2026 admin center: Screen and camera sharing, Copilot Release preferences (GA), Dataverse data available, AI providers for other large language models (split from subprocessors), AI models in preview, AI experiences enabled by usage-based billing, Copilot connector email notification
- **v1.1** — Added EU/EFTA-specific setting: Flexible inferencing during peak load periods (effective April 17, 2026)

---

## Overview

This guide covers the settings observed in **Copilot Settings → View all** in the Microsoft 365 admin center, plus related controls retained from earlier reviews. For each setting, it describes the control and recommends a baseline. A recommended value is not Microsoft's shipped default or evidence of the tenant's current configuration.

Settings are grouped into four functional categories. Existing section numbers are retained for links; Microsoft can move controls between tabs, so use **View all** when a category differs:

1. [User Access](#1-user-access)
2. [Data Access](#2-data-access)
3. [Copilot Actions](#3-copilot-actions)
4. [Other Settings](#4-other-settings)

> **Note on Visibility:** The admin center only shows settings for services licensed in your tenant. Not all settings below will appear in every customer environment.
>
> **⚠️ EU/EFTA Tenants Only:** The **Flexible inferencing during peak load periods** setting (Section 1.5) is exclusively visible to tenants with a sign-up country in the EU or EFTA. It does not appear in non-EU tenants. This setting became a high-priority action item as of April 17, 2026 when Microsoft changed the default to **enabled** for existing tenants. EU customers must review and make a deliberate choice.

---

## December 1, 2026 Catalog Review

![Microsoft 365 admin center Copilot Settings View all catalog showing 39 setting names, descriptions, and applicable products on December 1, 2026](Images/Copilot-Settings-View-All-2026-12-01.png)

The supplied screenshot contains **39 settings**, including **10 not covered in v1.6**. It shows names, descriptions, and applicable products, but no configured values. This review compares documentation and catalog coverage; it does not certify tenant compliance or change tenant settings. "Added" below means added to this guide, not a confirmed Microsoft release date.

Microsoft is also changing the product branding from Microsoft 365 Copilot to Microsoft Copilot. The table preserves the screenshot's labels; older section titles remain where useful for existing links.

### Screenshot-to-guide inventory

| # | Setting name in screenshot | Guide section | Review result |
|---|---|---|---|
| 1 | Work IQ data in local Code sessions (Frontier) | [2.13](#213-work-iq-data-in-local-code-sessions-frontier) | Added; local and cloud defaults differ |
| 2 | Web search for Microsoft Copilot | [1.1](#11-web-search-for-microsoft-365-copilot-and-microsoft-365-copilot-chat) | Existing; shorter catalog label |
| 3 | Screen and camera sharing | [1.13](#113-screen-and-camera-sharing) | Updated location; disabling Vision does not disable voice |
| 4 | Pin Microsoft Copilot app to the Windows taskbar | [1.3](#13-pin-microsoft-365-copilot-apps-to-the-windows-taskbar) | Corrected taskbar-setting location |
| 5 | Pin Copilot Chat | [1.2](#12-pin-microsoft-365-copilot-chat) | Existing |
| 6 | People Skills in Microsoft Copilot | [2.2](#22-people-skills-in-microsoft-365-copilot) | Corrected default-state guidance |
| 7 | Opal (Frontier) | [1.4](#14-opal-frontier) | Existing |
| 8 | Microsoft Copilot self-service purchases | [1.7](#17-microsoft-365-copilot-self-service-purchases) | Existing; branding change |
| 9 | Microsoft Copilot in admin centers | [1.8](#18-microsoft-365-copilot-in-admin-centers) | Updated Admin agent licensing and write-action behavior |
| 10 | Microsoft Copilot for Security | [1.6](#16-microsoft-copilot-for-security) | Existing; linked service |
| 11 | GitHub Copilot access (Frontier) | [1.15](#115-github-copilot-access-frontier) | Added; exact fly-out options/default need confirmation |
| 12 | GitHub account connection in Code (Frontier) | [2.14](#214-github-account-connection-in-code-frontier) | Added; separate from GitHub Copilot CLI access |
| 13 | Fabric data in Microsoft Copilot | [2.12](#212-fabric-data-in-microsoft-copilot) | Corrected default and Power BI scope |
| 14 | Experimental and preview AI models | [2.9](#29-experimental-and-preview-ai-models) | Corrected data-handling and default assumptions |
| 15 | Custom link for blocked Microsoft Copilot app | [4.5](#45-custom-link-for-blocked-microsoft-copilot-app) | Existing |
| 16 | Copilot video generation | [3.2](#32-copilot-video-generation) | Existing |
| 17 | Copilot response sharing | [2.16](#216-copilot-response-sharing) | Added; applies to session and response sharing |
| 18 | Copilot pay-as-you-go billing | [1.12](#112-copilot-pay-as-you-go-billing) | Existing; distinct from discovery/request controls |
| 19 | Copilot in Teams meetings | [3.3](#33-copilot-in-teams-meetings) | Corrected policy values and enforcement limits |
| 20 | Copilot in Power Platform and Dynamics 365 | [2.4](#24-copilot-in-power-platform-and-dynamics-365) | Existing; linked service |
| 21 | Copilot in Edge | [1.10](#110-copilot-in-edge) | Existing; separate from browser actions |
| 22 | Copilot image generation | [3.1](#31-copilot-image-generation) | Existing |
| 23 | Copilot Frontier | [1.9](#19-copilot-frontier) | Existing preview-access gate |
| 24 | Copilot feedback and diagnostic logs | [4.2](#42-copilot-diagnostic-logs) | Updated catalog label and feedback-policy distinction |
| 25 | Copilot execution location (Frontier) | [3.5](#35-copilot-execution-location-frontier) | Added; verify cloud/local policy |
| 26 | Copilot Custom Dictionary | [4.1](#41-copilot-custom-dictionary) | Existing |
| 27 | Copilot connector email notification | [4.4](#44-copilot-connector-email-notification) | Removed unsupported admin-only/mailbox-routing assumptions |
| 28 | Copilot AI disclaimer | [4.3](#43-copilot-ai-disclaimer) | Existing |
| 29 | Business Applications data in Work IQ available to Copilot | [2.7](#27-business-applications-data-in-work-iq-available-to-copilot) | Existing; tenant default already documented as All users |
| 30 | Build apps in Copilot | [3.7](#37-build-apps-in-copilot) | Added; All users default, Cowork scope |
| 31 | Browser use in Microsoft Copilot | [3.8](#38-browser-use-in-microsoft-copilot) | Added; distinguish local and remote browser controls |
| 32 | Azure DevOps data in Microsoft Copilot | [2.15](#215-azure-devops-data-in-microsoft-copilot) | Added; current default needs confirmation |
| 33 | Automatic approval in Copilot (Frontier) | [3.6](#36-automatic-approval-in-copilot-frontier) | Added; Code auto-approve availability defaults On |
| 34 | AI providers operating as Microsoft subprocessors | [2.5](#25-ai-providers-operating-as-microsoft-subprocessors) | Corrected Anthropic defaults; December 9 change |
| 35 | AI providers operating as independent processors | [2.8](#28-ai-providers-operating-as-independent-processors) | Clarified provider-specific terms and retention |
| 36 | AI experiences enabled by usage-based billing | [2.10](#210-ai-experiences-enabled-by-usage-based-billing) | Deprecated discovery control; not a spending gate |
| 37 | Agents | [2.6](#26-agents) | Existing; related governance page in 3.4 |
| 38 | Advanced package uploads | [2.11](#211-advanced-package-uploads) | Removed stale future deadline; verify current audience |
| 39 | Access requests to usage-based billing experiences | [1.16](#116-access-requests-to-usage-based-billing-experiences) | Added; replaces discovery control, requests default to All users |

### Changes to review first

- **Automatic approval:** Microsoft documents the ability to use Code auto-approve as On by default. Allowing users to bypass individual confirmations needs a separate decision from granting preview access.
- **Default-on data features:** Anthropic is enabled for most commercial tenants outside EU/EFTA/UK; People Skills inferencing is enabled for Copilot/Viva users after setup; Fabric/Power BI grounding is enabled by default. None should be treated as an untouched, default-off control.
- **December 9, 2026:** For the EU/EFTA/UK Anthropic setting, an unselected option or **All users for Microsoft 365 apps only** becomes **All users**. Explicit **No users** and specific-user/group selections remain unchanged. Review [2.5](#25-ai-providers-operating-as-microsoft-subprocessors) before that date.
- **Billing:** Discovery, requesting access, and assigning a spending policy are different controls. Turning off discovery or access requests does not revoke a user's existing spending policy.
- **Generated apps and shared responses:** Restricting creation or new sharing does not recall existing apps, exported content, or recipients' conversation copies.

### Previously documented settings not visible here

Flexible inferencing (1.5), Copilot in Bing/Edge/Windows (1.11), Copilot Release preferences (1.14), and Data security and compliance (2.3) are absent from this screenshot. Absence does not prove retirement: check regional eligibility, rollout, and the linked service. Microsoft Learn still documents the Bing/Edge/Windows information entry and Purview shortcut.

Microsoft Learn additionally lists **Recommendations for Microsoft Copilot licensing**, absent from both this screenshot and v1.6. It is documented separately in [2.17](#217-recommendations-for-microsoft-copilot-licensing); its presence in this tenant is unconfirmed.

### Evidence still needed from the tenant

Open the relevant fly-outs and record the saved audience, exclusions, available choices, and review date. In particular, confirm the exact options/default for **GitHub Copilot access (Frontier)**, the default and integration details for **Azure DevOps data**, and whether **Browser use** exposes local browsing, remote browsing, or separate controls in this rollout. Public documentation supports the related capabilities but does not establish those exact tenant values. The screenshot's reference to sensitivity-label restrictions under **Copilot response sharing** also needs a fly-out capture; current Learn guidance describes the primary sharing switch without enumerating those label options.

---

## Prerequisites for Copilot Readiness

Before configuring these settings, the following foundations must be in place:

- **MFA enforced** for all users via Entra Conditional Access (phishing-resistant preferred)
- **Microsoft Purview Audit** enabled at the tenant level
- **Sensitivity labels** deployed and applied to high-value content
- **SharePoint oversharing** remediated (disable "Everyone except external users" at tenant level; review SAM Access Review reports)
- **Entra roles** reviewed — use the AI Administrator role rather than Global Administrator for Copilot management tasks

---

## 0. Optimize Tab Readiness Scorecard

> **This is a separate admin center surface from the "View all" settings catalog documented in Sections 1–4 below.** Navigate to **Microsoft 365 admin center → Copilot → Optimize** (not Settings → View all) to see this guided checklist. It presents a rolling scorecard with **Required / Recommended / Optional** counts and groups checks into four categories, each showing a live Status and Impact column per item. Some items map 1:1 to settings already documented elsewhere in this guide; others (marked **NEW** below) are not represented anywhere else and should be tracked here.

**Historical tenant snapshot (September 26, 2026; not revalidated by the December catalog screenshot):** Two categories required action — **Prevent SharePoint content from being overshared** (0% files protected) and **Enable connectors** (no connectors available to users). One category needed review — **Enhance data compliance for Copilot interactions** (55% complete). The statuses below describe that earlier snapshot, not the current tenant posture.

### 0.1 Deployment essentials

| Check | Status | Impact | Baseline Recommendation |
|---|---|---|---|
| Users on supported update channel | -- (not yet evaluated) | -- | **NEW** — Standardize Microsoft 365 Apps update channel (Current Channel or Monthly Enterprise Channel) org-wide; devices on deprecated/unsupported channels should be remediated via Intune/Config Manager policy |
| Turn on web search for Microsoft 365 Copilot and Microsoft 365 Copilot Chat | -- (not yet evaluated) | -- | Related to Section 1 (User Access) web-grounding settings — enable deliberately, with awareness that web results are returned unfiltered by DLP |
| Assign someone the AI administrator role | -- (not yet evaluated) | -- | Prerequisites section (previously prose-only) — **promote to a discrete tracked item**; assign to a named individual, not Global Administrator |
| Pre-requisite licenses assigned | -- (not yet evaluated) | -- | Prerequisites section (implicit) — confirm Microsoft 365 Copilot licenses are assigned to all intended pilot/rollout users |
| Allow the Copilot app for your end users | -- (not yet evaluated) | -- | Section 1 (User Access) app-availability settings — enable only after Sections 1–2 baseline settings are configured |

### 0.2 Data security

| Check | Status | Impact | Baseline Recommendation |
|---|---|---|---|
| Prevent SharePoint content from being overshared | 🔴 **Action required** | Files protected: 0% | Prerequisites section (prose: "SharePoint oversharing remediated") — **promote to a discrete tracked item and prioritize immediately**: run a SharePoint Advanced Management oversharing report and remediate before wide Copilot rollout. 0% protected is a real, unresolved tenant gap |
| Enhance data compliance for Copilot interactions | 🟠 Action recommended | Actions completed: 55% | **NEW** — likely maps to Purview Communication Compliance / Insider Risk Management policies extended to Copilot; review the remaining 45% of recommended actions |
| Prevent data leakage in Copilot interactions | 🟢 Completed | Enforcing for 100% of people | **NEW** — confirmed Purview DLP policies extend to Copilot interaction surfaces (prompts/responses) for all users; no action needed, keep documented as a maintained control |
| Turn on audit logs for your org | 🟢 Completed | On for everyone | Prerequisites section ("Microsoft Purview Audit enabled") — **promote to a discrete tracked item**; confirmed enabled org-wide, no action needed |

### 0.3 Workflow enablement

| Check | Status | Impact | Baseline Recommendation |
|---|---|---|---|
| Enable connectors | 🔴 **Action required** | No connectors available to users | **NEW** — ⚠️ **Real, unresolved tenant gap, not just a documentation gap.** No Copilot connectors are configured, which directly limits Copilot's ability to ground responses in enterprise data sources. Review and enable approved connectors (SharePoint, Teams, Exchange, or third-party) as a priority action |
| Allow agent access for users | -- (not yet evaluated) | -- | **NEW** — controls whether end users can access/use Copilot agents at all; review before broader agent rollout |
| Allow access to agents built by your org | -- (not yet evaluated) | -- | **NEW** — governs internally-authored Declarative Agents; scope to approved publishers/makers before enabling broadly |
| Allow access to agents built by external providers | -- (not yet evaluated) | -- | **NEW** — higher-risk than org-built agents; recommend disabled or allow-listed only until a vetting process exists |
| Allow access to agents built by Microsoft | -- (not yet evaluated) | -- | **NEW** — lowest-risk agent category (first-party); reasonable to enable once other Deployment/Data security items are green |
| Deploy agents to your organization | -- (not yet evaluated) | -- | **NEW** — the actual deployment/publishing action for agents to the tenant; sequence this last, after all four access-control items above are configured |

### 0.4 User experiences

| Check | Status | Impact | Baseline Recommendation |
|---|---|---|---|
| Pin Copilot apps to the Windows taskbar | 🟠 Action recommended | Off for everyone | **NEW** — low-risk UX/adoption setting; currently off for everyone — enable at discretion once governance items in 0.1–0.3 are resolved, not a security priority |
| Copilot in Teams meetings | 🟢 Completed | On for everyone | **NEW** — confirmed enabled org-wide; no action needed |
| Allow Anthropic as Microsoft subprocessor | 🟢 Completed | On for everyone | Related to Section 2 (Data Access) subprocessor/AI-provider settings already documented — confirmed enabled org-wide; verify this decision still matches current subprocessor risk review |
| Pin Copilot in the Microsoft 365 apps | -- (not yet evaluated) | -- | **NEW** — low-risk UX/adoption setting; not yet evaluated |
| Enable multimodal input and output for Copilot | -- (not yet evaluated) | -- | **NEW** — controls image/voice input-output capabilities; review against data-handling policy before enabling, not yet evaluated |

---

## 1. User Access

Settings in this tab control who can access Copilot across Microsoft products and services.

---

### 1.1 Web Search for Microsoft 365 Copilot and Microsoft 365 Copilot Chat

| Field | Value |
|---|---|
| **Admin Location** | Configured via Cloud Policy in Microsoft 365 Apps admin center (link from this setting) |
| **Applies to** | Microsoft 365 Copilot, Microsoft 365 Copilot Chat |
| **Default State** | Enabled |

**What it does:** When enabled, Copilot can augment its responses with content retrieved from public web search (Bing). This enhances the quality and currency of answers but means Copilot queries may include organizational context in web-facing search requests.

**Security/Compliance Relevance:** Enterprise data protection (EDP) applies to prompts and responses when users are signed in with a Microsoft Entra account. However, web-grounded queries do leave the Microsoft 365 trust boundary to reach Bing. Data sent as part of grounding requests is subject to Microsoft's [Bing search privacy statement](https://privacy.microsoft.com/en-us/privacystatement).

**Baseline Recommendation:** **Enable with monitoring**

Web search is a core productivity value of Copilot Chat and is expected to be on by default in most deployments. The risk is low for organizations with EDP, as the Entra-authenticated session provides enterprise protections. Organizations handling classified or highly sensitive data may choose to disable it via Cloud Policy. Audit Copilot interaction logs in Purview to confirm data patterns.

---

### 1.2 Pin Microsoft 365 Copilot Chat

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Pin Copilot Chat |
| **Applies to** | Microsoft 365 Copilot Chat, Microsoft 365 Copilot app, Microsoft 365 |
| **Default State** | Off (may be pinned by default with Copilot license) |

**What it does:** Pins Microsoft 365 Copilot Chat to the navigation bar in Teams, Outlook, and the Microsoft 365 Copilot app, providing users quick access.

**Security/Compliance Relevance:** Low direct security impact. However, surfacing Copilot Chat prominently increases usage volume, which in turn increases the importance of having Purview audit enabled and data governance controls in place before rollout.

** Baseline Recommendation:** **Enable only after Purview audit and sensitivity labels are deployed**

Pinning accelerates adoption. This is a rollout readiness gate — enable it once the organization is ready to support Copilot usage at scale. Premature enablement without data governance foundations may surface oversharing risks.

---

### 1.3 Pin Microsoft 365 Copilot Apps to the Windows Taskbar

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Pin Microsoft Copilot app to the Windows taskbar |
| **Applies to** | Microsoft 365 Copilot, Windows |
| **Default State** | Off |

**What it does:** Pins the Microsoft 365 Copilot app to the Windows taskbar for quick user access.

**Security/Compliance Relevance:** Minimal direct security impact. Increases surface area of Copilot interaction across the device experience.

** Baseline Recommendation:** **Enable at discretion after governance readiness confirmed**

This is an end-user adoption control. Apply the same readiness gate as 1.2 — confirm Purview audit, sensitivity labels, and SharePoint governance are in place before broadly enabling taskbar pinning.

---

### 1.4 Opal (Frontier)

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Opal (Frontier) |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | Off (no users have access by default) |

**What it does:** Opal is an experimental, isolated browsing agent that runs on Microsoft-managed Cloud PCs. It allows Copilot to perform multi-step web-based tasks in a sandboxed environment. Admins must grant access to specific security groups and configure an allow-list of permitted websites via the Opal Admin Portal. All browsing outside the allow-list is blocked by default.

**Security/Compliance Relevance:** High — Opal provisions Windows 365 Cloud PCs in your tenant via Intune. The initial setup creates device groups and policies that **must not be modified**. Opal represents an expanded attack surface: it is an agentic AI with the ability to browse the web and interact with external sites on behalf of users. Website allow-listing is the primary control.

** Baseline Recommendation:** **Disabled (default) — Enable only for approved pilot groups with explicit allow-list governance**

Opal is a Frontier (experimental) capability. It should not be deployed broadly until the organization has a mature AI governance program, acceptable use policies for agentic AI, and a documented allow-list review process. Do not enable for all users. If piloting, restrict to a named security group and audit all Opal sessions.

---

### 1.5 Flexible Inferencing During Peak Load Periods *(EU/EFTA Tenants Only)*

![Copilot Settings - Flexible Routing](https://github.com/Jhope188/LearnGraphAPI/blob/main/Baseline/AdminCenter/Images/EU_vs_US_Copilot_Comparison.png)

> **⚠️ EU/EFTA Exclusive Setting** — This setting is only visible in tenants whose sign-up country/region is in the EU or EFTA. It will not appear in US, UK, or other non-EU tenant admin centers. Tenants with multi-geo licenses are also excluded.

![Flexible inferencing setting visible in the Contoso Electronics EU tenant Copilot Settings page](https://github.com/Jhope188/LearnGraphAPI/blob/main/Baseline/AdminCenter/Images/EU_vs_US_Copilot_Comparison.png)
*The "Flexible inferencing during peak load periods" setting appearing in an EU-tenanted Microsoft 365 admin center (Contoso Electronics example). This setting does not appear in non-EU tenants.*

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Flexible inferencing during peak load periods |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | **On** for tenants created after March 25, 2026; **On** for existing tenants from April 17, 2026 (unless individually opted out) |
| **Eligibility** | EU and EFTA sign-up country tenants only; not available to multi-geo tenants |
| **Microsoft Docs** | [Flex routing (EU and EFTA)](https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-flex-routing) |

**What it does:** When enabled, Microsoft may route Copilot LLM inferencing workloads to data centers **outside the EU Data Boundary** — specifically to the United States, Canada, or Australia — during periods of peak EU GPU capacity demand. Inferencing is the actual AI processing step: executing a user's prompt to produce a Copilot response (e.g., summarizing an email, drafting a document).

This is not a data storage change. Data at rest continues to reside within the EU Data Boundary. However, during inferencing, the prompt payload — which may include email content, document excerpts, meeting transcripts, system prompts, and metadata — is processed on infrastructure outside the EU boundary. A limited amount of pseudonymized data may also be stored outside the EU for security and operational purposes.

When disabled (opt-out), LLM inferencing remains within the EU Data Boundary at all times, even during peak periods, accepting potential latency or throttling instead.

**Security/Compliance Relevance:** **Critical for EU/EFTA customers.** This setting has direct implications for:

- **GDPR compliance** — Transfer of personal data in prompts to third countries (US, Canada, Australia) requires a legal transfer mechanism (e.g., adequacy decision, Standard Contractual Clauses). Microsoft's EU Data Boundary commitment is suspended for inferred data when flex routing is active.
- **NIS2 and DORA** — Organizations subject to NIS2 (critical infrastructure operators) or DORA (financial sector) face sector-specific data localization or resilience requirements that may be incompatible with cross-boundary inferencing.
- **Internal data governance policies** — Many European organizations have data governance policies requiring processing to stay within specific geographic boundaries regardless of legal adequacy.
- **Sector-specific regulation** — Healthcare (GDPR + national health data laws), financial services, and public sector organizations often face additional restrictions.

Microsoft's position: Data remains **encrypted in transit and at rest**, and full data residency commitments continue to apply to stored data. The EU Data Boundary compliance framework is maintained except for the transient inferencing step.

**Key nuance for :** This is a default-enabled opt-**out** model as of April 17, 2026 — a reversal from the historically conservative approach of requiring EU customers to explicitly opt in to cross-boundary processing. This means EU customer tenants that have not actively reviewed this setting may already be routing inferencing outside the EU without realizing it.

** Baseline Recommendation:** **Disabled ("Do not allow flex routing") for regulated industries and all customers with explicit EU data residency commitments**

The default-on posture is a meaningful compliance risk for European customers. The  baseline for EU/EFTA tenants is to:

1. **Audit all EU customer tenants immediately** — Check whether this setting is currently enabled (On) or disabled (Off)
2. **Default to disabled** for any customer operating in financial services, healthcare, public sector, or any organization with documented EU data residency requirements
3. **Engage DPO/Legal** — The decision to allow or disallow flex routing should be a documented legal/privacy decision, not a technical one made in isolation
4. **Document the decision** — Whichever state is chosen, record the business and legal rationale as part of the organization's AI governance documentation (supports GDPR accountability principle and EU AI Act obligations)
5. **Monitor for performance impact** — If flex routing is disabled and users experience significant Copilot degradation, that is the expected Microsoft-documented trade-off; performance concerns do not override compliance requirements

For customers where performance is critical and legal has cleared cross-boundary processing via applicable transfer mechanisms (e.g., Microsoft's SCCs / EU-US Data Privacy Framework adequacy decision), enabling flex routing with documented approval is acceptable.

---

### 1.6 Microsoft Copilot for Security

| Field | Value |
|---|---|
| **Admin Location** | Shortcut to [https://securitycopilot.microsoft.com](https://securitycopilot.microsoft.com) |
| **Applies to** | Microsoft Copilot for Security |
| **Default State** | N/A (shortcut — configured in Security Copilot portal) |

**What it does:** This is a direct shortcut to the Microsoft Security Copilot portal. Configuration (capacity provisioning, role assignment, audit log enablement) is performed inside the Security Copilot portal by a Security Administrator with the Owner role.

**Security/Compliance Relevance:** Security Copilot is a standalone product licensed via Security Compute Units (SCUs). Access is role-controlled. Organizations should enable Purview audit logging within Security Copilot (Owner Settings → Logging audit data in Microsoft Purview) to capture all prompts, responses, and admin actions.

** Baseline Recommendation:** **Configure audit logging in Purview from day one; use RBAC to limit who has the Copilot Owner role**

At minimum: enable audit logging, assign the Security Copilot Analyst and Owner roles to named individuals (not broad groups), and review the Security Copilot Cost Estimator before committing SCU capacity.

---

### 1.7 Microsoft 365 Copilot Self-Service Purchases

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Microsoft 365 Copilot self-service purchases |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | Allow |

**What it does:** Controls whether end users can purchase or trial Microsoft 365 Copilot licenses without admin approval. Three options: **Allow**, **Allow trials only**, or **Do not allow**.

**Security/Compliance Relevance:** Medium — self-service purchases can result in unlicensed or shadow AI usage that bypasses organizational governance controls. Users who self-provision Copilot may not have completed required AI awareness training and may begin using Copilot against ungoverned data.

** Baseline Recommendation:** **Set to "Do not allow"**

Self-service license procurement bypasses procurement governance and may result in users accessing Copilot before data governance (Purview, SharePoint oversharing remediation) is in place. Organizations should manage Copilot rollout deliberately, assigning licenses only after readiness prerequisites are confirmed. If piloting demand sensing is needed, use "Allow trials only" temporarily with a defined review process.

---

### 1.8 Microsoft 365 Copilot in Admin Centers

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Microsoft Copilot in admin centers |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | Microsoft 365 Admin agent is pre-installed for Microsoft 365 admins; no additional Copilot or Agent 365 license required for that agent |

**What it does:** Opens the controls for eligible Copilot admin experiences. Current [Microsoft 365 Admin agent guidance](https://learn.microsoft.com/copilot/manage/copilot-ai-admin-agent) describes an agent available in Microsoft Copilot Chat and admin surfaces that can read configuration and propose administrative changes. Existing Entra RBAC governs the data and actions available to each admin.

**Security/Compliance Relevance:** High for privileged sessions. Write or execute actions require explicit admin confirmation; the agent does not change the tenant on its own. Confirmed actions still use the admin's privileges and are recorded in the underlying workload audit logs. The earlier description of this as a read-only assistant requiring a Copilot license is no longer sufficient.

**Baseline Recommendation:** **Allow only for approved administrative workflows; retain explicit confirmation and least-privileged RBAC**

Use **Agents → Registry → Microsoft 365 Admin** to block the agent or scope its deployment when required. Do not rely solely on the legacy `CopilotForM365AdminExclude` group to govern the current Admin agent. Verify privileged workstation and just-in-time access controls, then test a read operation and an approved change in a test environment to confirm the approval and audit trail.

---

### 1.9 Copilot Frontier

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Copilot Frontier |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | No access (no users have access by default) |

**What it does:** Grants access to experimental and preview Copilot features across web apps (M365 Copilot app, Word, PowerPoint, Excel web), desktop/mobile apps (via the M365 Insider Beta Channel), and experimental Microsoft-built agents. Frontier features are pre-release and subject to change without notice.

**Security/Compliance Relevance:** High for production change management. Frontier capabilities are pre-release and can change or be withdrawn. Review the applicable preview terms, data handling, and audit support for each capability rather than assuming a common compliance status.

** Baseline Recommendation:** **Disabled for all users (default); pilot only via named security group if required**

Frontier access should be limited to a small, defined group (e.g., IT innovation team, Copilot champions) and never enabled tenant-wide. Before enabling, confirm that Frontier features are covered by your Microsoft Enterprise Agreement data processing terms.

---

### 1.10 Copilot in Edge

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Copilot in Edge (shortcut to Edge configuration policy) |
| **Applies to** | Microsoft Edge |
| **Default State** | Available by default in Edge for signed-in users |

**What it does:** This is a shortcut to create a Microsoft Edge configuration policy via the M365 admin center (Settings → Microsoft Edge → Configuration policies). Admins can use Edge management policies to control Copilot features in Edge, including whether users can access Copilot in the Edge sidebar.

**Security/Compliance Relevance:** Medium. Copilot in Edge can surface organizational data and browser content in Copilot responses. For managed devices, configuring Edge policies via Intune or the Edge Management Service ensures consistent Copilot behavior across the fleet.

** Baseline Recommendation:** **Configure Edge management policy to align with organizational AI use policy; ensure Entra account sign-in is enforced so enterprise data protection applies**

At minimum, deploy an Edge configuration policy that requires users to be signed in with their work account (to get EDP), and review whether sidebar Copilot access is appropriate for your organization's risk profile.

---

### 1.11 Copilot in Bing, Edge, and Windows

| Field | Value |
|---|---|
| **Admin Location** | Informational — not configurable in M365 admin center |
| **Applies to** | Bing, Microsoft Edge, Windows |
| **Default State** | Automatically available |

**What it does:** Describes Microsoft 365 Copilot Chat availability in Bing, Edge, and Windows. When users sign in with their Microsoft Entra work account, they receive enterprise data protection (EDP) for all Copilot Chat prompts and responses. Consumer Copilot (personal accounts) does not have EDP.

**Security/Compliance Relevance:** High awareness item. EDP is only active when the user is signed in with their Entra account. Organizations must enforce that work browsers use work accounts (via Entra device registration or Conditional Access browser policies) to ensure EDP coverage.

** Baseline Recommendation:** **Enforce Entra account sign-in in Edge via Conditional Access and Edge policies; educate users on the difference between work and personal Copilot sessions**

Use Conditional Access to require compliant devices for M365 access. Deploy an Edge policy (EnforceBrowserSignin or similar) to require work account sign-in. This ensures Copilot Chat in the browser always operates under EDP.

---

### 1.12 Copilot Pay-as-You-Go Billing

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Copilot pay-as-you-go billing |
| **Applies to** | Microsoft 365 Copilot Chat |
| **Default State** | Not configured by default |

**What it does:** Opens billing-policy setup for eligible Copilot Chat usage, including supported agent scenarios. The current catalog directs admins to **Billing & usage → Pay-as-you-go services**. It does not assign a full Copilot seat or automatically grant every usage-billed experience; review experience-specific licensing and spending-policy requirements.

**Security/Compliance Relevance:** Medium. Pay-as-you-go access grants Copilot Chat capabilities to users who have not gone through formal Copilot readiness or training. Billing policies must be defined to control cost exposure.

** Baseline Recommendation:** **Disable unless explicitly required; if used, apply a billing policy scoped to specific user groups**

Organizations without a broad Copilot license deployment should avoid open-ended pay-as-you-go unless they have the governance structures to support it. Unrestricted pay-as-you-go is both a financial risk and a potential governance gap.

---

### 1.13 Screen and Camera Sharing

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Copilot actions → Screen and camera sharing (or View all) |
| **Applies to** | Microsoft 365 Copilot, Microsoft 365 Copilot app |
| **Default State** | Enabled |

**What it does:** Allows users to share their screen content or camera feed as visual context with Microsoft 365 Copilot. The AI can analyze what is visible on screen or through the device camera to provide contextual assistance — for example, interpreting documents visible on screen, providing step-by-step guidance based on what is displayed, or answering questions about visible content.

**December review:** Microsoft lists this under Copilot actions as the Vision control. Turning it off does **not** disable voice; voice requires a separate policy review. See [Configure Microsoft Copilot settings](https://learn.microsoft.com/copilot/implement/configure-copilot-admin-center#configure-copilot-actions).

**Security/Compliance Relevance:** Medium-to-high. Screen and camera capture can inadvertently expose sensitive content: confidential documents on screen, PII visible in open windows, intellectual property, or regulated data. Unlike text prompts (which users consciously compose), visual input captures whatever happens to be visible at the time. Users may not realize that on-screen content is being processed by the AI. Audit log entries should be verified to confirm visual context interactions are captured in Purview.

**Baseline Recommendation:** **Enable with user awareness training and acceptable use policy coverage**

This is a meaningful productivity feature but requires users to understand that screen and camera content is transmitted to Microsoft AI services for processing. Before enabling broadly:
1. Confirm visual context interactions are captured in Purview Unified Audit Log
2. Ensure the organization's AI acceptable use policy explicitly covers visual input modalities
3. Consider restricting to specific roles or groups if the organization handles classified, regulated, or highly confidential on-screen content

---

### 1.14 Copilot Release Preferences: General Availability

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → User access → Copilot Release preferences |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | General Availability (standard release) |

**What it does:** Controls the release cadence at which your organization receives new Microsoft 365 Copilot features. Options typically include **General Availability** (standard, broad rollout after full validation) and **Targeted Release** / early access programs (features released ahead of GA to a subset of users). This setting determines whether your tenant is at the front of the release wave or on the standard schedule.

**Security/Compliance Relevance:** Medium. Receiving new Copilot features ahead of GA means those capabilities may have less time in the Microsoft security review cycle before reaching your users. New agentic features, expanded data access capabilities, and new AI modalities arriving via early release may not yet be covered by your existing acceptable use policies, Purview configurations, or compliance assessments. GA release provides maximum time for security teams to review, test, and update governance controls before features reach production.

**Baseline Recommendation:** **Set to General Availability (standard release) for production tenants; use Targeted Release only for a defined IT pilot group**

Do not enroll the full production tenant in targeted/early release for Copilot. If you want early visibility into upcoming features, create a separate test group (typically 1–5% of users, IT staff only) enrolled in targeted release, while the remaining users stay on GA cadence. This allows security review of new capabilities before they reach the broader user population.

---

### 1.15 GitHub Copilot Access (Frontier)

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → GitHub Copilot access (Frontier) |
| **Applies to** | GitHub Copilot CLI (screenshot) |
| **Default State** | Not established by the screenshot or the public documentation reviewed; inspect the fly-out |
| **Evidence** | December 1 screenshot; related [GitHub Copilot CLI / Work IQ quickstart](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/quickstart/github-copilot-cli) |

**What it does:** The catalog description says this allows Microsoft 365 sign-in to GitHub Copilot and access to organizational data through Work IQ. This is a different direction of access from connecting a GitHub account inside Copilot Code (2.14). The Work IQ quickstart confirms that CLI requests authenticate with Entra ID and run subject to the user's permissions and tenant policy, but it does not document this exact Frontier fly-out or its licensing effects.

**Security/Compliance Relevance:** Organizational context can enter a coding-agent workflow. Source permissions still apply, but the client, tools, and destinations used after retrieval need review. Do not infer that this setting grants repository access, replaces GitHub licensing, or controls every Work IQ client.

**Baseline Recommendation:** **Keep access restricted pending review; use an approved developer pilot where supported**

Record the available audience choices before changing anything. Confirm sign-in behavior, effective data access, applicable terms, audit coverage, and billing with a pilot user. Apply GitHub-side organization policies and MCP controls separately.

---

### 1.16 Access Requests to Usage-Based Billing Experiences

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → All settings → Access requests to usage-based billing experiences; Learn also calls the entry "Access to usage-based billing experiences" |
| **Applies to** | Cowork, Copilot Code, and supported usage-billed experiences |
| **Default State** | **All users** can request a spending policy |
| **Options** | All users / Specific users and groups / No users |
| **Role note** | The current setting-specific article lists Global Administrator; verify supported delegated roles before using elevated access |
| **Microsoft Docs** | [Access requests to usage-based billing experiences](https://learn.microsoft.com/copilot/implement/request-access-usage-based-billing-experiences) |

**What it does:** Controls whether a user without a spending policy can ask an administrator for access. **No users** replaces the request flow with a Learn More link. Changes can take up to 24 hours.

**Security/Compliance Relevance:** This controls the request path, not approval, billing activation, or a spending limit. Allowing a request does not assign a policy. Blocking requests does not remove policies already assigned.

**Baseline Recommendation:** **Specific users and groups for a managed pilot; No users if requests must go through the service desk**

Name an approver and budget owner. Grant actual access separately through **Copilot → Cost Management**, with a scoped spending policy. Review this replacement alongside the deprecated discovery control in 2.10.

---

## 2. Data Access

Settings in this tab control how Copilot accesses and handles organizational information.

---

### 2.1 Web Search for Microsoft 365 Copilot and Microsoft 365 Copilot Chat

*(Covered in section 1.1 — this setting appears in the Data Access view as well)*

---

### 2.2 People Skills in Microsoft 365 Copilot

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → People Skills (shortcut to Settings → Viva → Data management → People Skills) |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | After setup, People Skills experiences are On and privacy controls generally allow opt-out. AI inferencing is On for Copilot/Viva users; expansion to Microsoft 365 E3/E5 users is Off by default |
| **Microsoft Docs** | [Privacy, sharing, and access controls](https://learn.microsoft.com/copilot/manage/people-skills-sharing-inferencing-controls); [Skills library and E3/E5 inferencing](https://learn.microsoft.com/copilot/manage/people-skills-manage-skills-library) |

**What it does:** An AI-powered service that builds skill profiles for employees based on their work activity in Microsoft 365 (documents authored, meetings attended, etc.). These inferred skills are used to personalize Copilot experiences and can surface employees as subject matter experts.

**Security/Compliance Relevance:** High — People Skills generates inferred personal data about employees (skill profiles). Organizations must assess whether this processing is permissible under applicable employment laws (GDPR, local labor regulations). Employees may have rights to access or correct their inferred skill data.

**Baseline Recommendation:** **Review the existing configuration now; disable or scope inferencing pending a DPIA or equivalent review**

Do not treat this as an untouched default-off feature. Review **People Skills user experiences**, **Skills AI Inferencing**, **Skills Profile Visibility**, and **Show AI-Inferred skills**, including inherited parent controls and user opt-in/opt-out behavior. Obtain HR, Legal, and Privacy approval before expanding access. Explain to employees how inferred skills are generated and shared; check Viva Insights data sharing separately.

**Deletion warning:** Turning off the parent **People Skills user experiences** control permanently deletes affected users' historical skills data. Re-enabling it does not restore that data. Review the narrower inferencing/visibility controls before using the parent switch as a temporary rollout pause.

---

### 2.3 Data Security and Compliance

| Field | Value |
|---|---|
| **Admin Location** | Shortcut to Microsoft Purview portal |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | N/A — shortcut to Purview |

**What it does:** This entry is a navigation shortcut to the Microsoft Purview portal, specifically to DSPM for AI (Data Security Posture Management for AI). It surfaces the Purview capabilities that directly govern Copilot data handling: DSPM for AI, Insider Risk Management, Sensitivity Labels, Retention Policies, Communication Compliance, Audit, and eDiscovery.

**Security/Compliance Relevance:** Critical. This is the entry point for the entire Copilot data governance layer.

** Baseline Recommendation:** **Complete all Purview Copilot readiness steps before enabling Copilot broadly**

The minimum Purview baseline for Copilot readiness includes:

1. Enable Microsoft Purview Unified Audit Log
2. Activate DSPM for AI and complete the onboarding assessment
3. Apply sensitivity labels to at least high-value/confidential content
4. Configure a Communication Compliance policy to detect risky Copilot interactions (E5 license)
5. Configure Copilot interaction retention policies in Data Lifecycle Management
6. Run the DSPM for AI "one-click policies" to capture prompts/responses for review

---

### 2.4 Copilot in Power Platform and Dynamics 365

| Field | Value |
|---|---|
| **Admin Location** | Shortcut to Power Platform admin center |
| **Applies to** | Microsoft 365 Copilot, Power Platform, Dynamics 365 |
| **Default State** | N/A — shortcut |

**What it does:** Navigates to the Power Platform admin center where admins control Copilot, generative AI, and agent settings for Power Apps, Power Automate, Power Pages, Copilot Studio, and Dynamics 365.

**Security/Compliance Relevance:** Medium-to-high. Power Platform Copilot features can access organizational data through Dataverse, SharePoint connectors, and other integrations. Copilot Studio agents can be built by end users if maker permissions are not restricted.

** Baseline Recommendation:** **Review and restrict Copilot features in Power Platform through the Power Platform admin center; apply DLP policies to prevent sensitive connector use in Copilot-enabled flows**

Key actions: restrict who can create Copilot Studio agents (limit to licensed makers), apply Data Loss Prevention (DLP) policies to block sensitive connectors from being used in AI-powered automations, and review the Copilot generative AI settings per-environment.

---

### 2.5 AI Providers Operating as Microsoft Subprocessors

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → AI providers operating as Microsoft subprocessors |
| **Applies to** | Microsoft Copilot, Copilot Studio, Microsoft 365, Cowork where supported |
| **Default State** | Provider- and region-specific. Anthropic is **On for most commercial tenants outside EU/EFTA/UK**; regional exceptions and app-only selections require review |
| **Microsoft Docs** | [Claude models from Anthropic in Microsoft Online Services](https://learn.microsoft.com/copilot/implement/connect-to-ai-subprocessor); [EU/EFTA/UK app-only setting changes](https://learn.microsoft.com/copilot/implement/copilot-anthropic-apps) |

**What it does:** Controls access to third-party model providers acting as Microsoft subprocessors under Microsoft's Product Terms and Data Protection Addendum. Provider-level user/group assignments apply across supported experiences. For Anthropic, distinguish these models from independently processed models with provider data retention (2.8).

**Security/Compliance Relevance:** High. Microsoft's contractual safeguards apply to subprocessor use, but processing location and provider-specific commitments still need review. Microsoft announces Claude's EU Data Boundary rollout starting in December 2026; do not assume completion for every tenant or model on December 1.

**Baseline Recommendation:** **Check the saved provider audience; explicitly disable or scope access until the provider review is approved**

**Action before December 9, 2026 (EU/EFTA/UK):** Microsoft is removing **All users for Microsoft 365 apps only**. That selection, or no previous selection, becomes **All users**, widening availability beyond Word/Excel/PowerPoint. Explicit **No users** and specific-user/group selections remain unchanged. Review Message center's November 9 notice beginning "Action may be required: Claude models in Microsoft Copilot" and save the intended audience before the change.

Document provider approval, processing-location requirements, and permitted data classes. Disabling a subprocessor can also disable experiences that depend on its models; test the impact before changing production access.

---

### 2.6 Agents

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → Agents |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | Enabled; users can access agents by default |

**What it does:** Controls access to Copilot agents — AI assistants that focus on specific tasks and can be built internally or installed from the Microsoft 365 app store. Admins can restrict who can access agents and what types of agents (Microsoft-built, partner-built, custom) users can install.

**Security/Compliance Relevance:** High. Agents can access organizational data through Microsoft Graph, SharePoint, Exchange, and third-party connectors. Poorly governed agent deployment is a significant data exfiltration and oversharing risk. Agents built in Copilot Studio by end users (if maker permissions are unrestricted) can expose sensitive data.

** Baseline Recommendation:** **Restrict agent access to IT-vetted agents only; disable user self-installation of third-party agents**

Configure the Agents page to:
- Allow only Microsoft-built agents by default
- Require admin approval for partner/ISV agents (via Integrated Apps in admin center)
- Restrict Copilot Studio maker permissions to licensed, trained staff
- Monitor agent usage via Purview DSPM for AI and the Copilot usage reports

---

<a id="27-business-applications-data-in-work-iq-available-to-copilot"></a>

### 2.7 Business Applications Data in Work IQ Available to Copilot *(renamed — formerly "Dataverse Data Available in Microsoft 365 Copilot")*

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → Business Applications data in Work IQ available to Copilot |
| **Applies to** | Microsoft 365 Copilot, Copilot Chat, Power Apps, Dynamics 365 |
| **Default State** | **All users** (confirmed via Microsoft Learn — this is **not** off by default) |

**What it does:** This is the tenant-level control in a three-level cascading setting that governs whether Microsoft 365 Copilot can access business data stored in Microsoft Dataverse — the underlying data platform for Dynamics 365 and Power Apps, now marketed under the **Work IQ** umbrella (business skills, semantic modeling, and Dataverse access through Copilot Chat, Research, and Agent Builder). The three levels:
1. **Tenant level (this setting, Microsoft 365 admin center):** allows or blocks bidirectional data sharing between Microsoft 365 Copilot Chat and Dataverse across the whole tenant. Options are No users / All users (default) / Specific groups.
2. **Environment level (Power Platform admin center):** the **Work IQ** environment setting turns on business skills/semantic modeling/Dataverse access for that specific environment.
3. **App level (Power Apps maker portal):** the per-app "Enable Copilot in model-driven apps" setting determines which apps actually share data.
All three must be on for a given app's data to reach Copilot — but the tenant-level setting documented here is **on for everyone by default**, so it's not the gate most admins assume it is.

**Security/Compliance Relevance:** Critical. Dataverse frequently stores some of the most sensitive business data in an organization: customer records, financial transactions, HR information, sales pipeline data, and operational records. Because the tenant-level setting is **on by default**, any environment/app where an owner later turns on Work IQ or app-level Copilot access will immediately start sharing data with Microsoft 365 Copilot — with no additional tenant-level prompt or approval. Access control in Dataverse relies on environment-level security roles and column-level security — organizations must confirm these controls are correctly scoped, and should not assume the tenant-level setting is currently blocking anything.

**Baseline Recommendation:** **Check this today — it is likely already on. Restrict to a named group or disable until a Dataverse data governance review is complete.**

1. **Do not assume this is off.** Verify the actual tenant-level configuration in Copilot → Settings → Data access → Business Applications data in Work IQ available to Copilot — the shipped default is All users.
2. Audit what data exists in Dataverse environments (Dynamics 365, Power Apps) and confirm sensitivity classification is complete
3. Verify environment-level security roles are correctly scoped (principle of least privilege)
4. Confirm sensitivity labels or equivalent access controls are applied to regulated Dataverse tables
5. Engage the Power Platform / Dynamics 365 team — this is not a decision for the Microsoft 365 admin alone; both the tenant-level and environment-level (Work IQ) settings need a deliberate owner

---

<a id="28-ai-providers-operating-as-independent-processors"></a>

### 2.8 AI Providers Operating as Independent Processors *(renamed — formerly "AI Providers for Other Large Language Models")*

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → AI providers operating as independent processors |
| **Applies to** | Copilot Studio, Microsoft 365 Copilot, Microsoft 365 |
| **Default State** | Off by default |

**What it does:** Manages third-party model use where the provider acts under its own processing commitments and terms, rather than as a Microsoft subprocessor for that use. The distinction is contractual and model-specific; the same provider can have models in both categories.

**Security/Compliance Relevance:** Very high. Review the terms for the actual model, not just the provider name. Microsoft's [Anthropic guidance](https://learn.microsoft.com/copilot/implement/connect-to-ai-subprocessor#opt-in-to-allow-use-of-anthropic-models-with-data-retention) documents separately opted-in models with data retention under Anthropic's commercial terms and DPA. Ordinary subprocessor approval does not approve those models or their retention practices.

**Baseline Recommendation:** **Disabled; do not enable without a full legal, privacy, and security review of each specific provider**

This represents a higher risk category than subprocessor-model providers. Any enabling decision must include: documented legal review of the provider’s data processing terms, DPA execution with the provider, confirmation of compliance with applicable data protection laws, and explicit sign-off from the DPO/legal team. Should not be enabled for any workflows involving regulated data (PII, financial, health).

---

<a id="29-experimental-and-preview-ai-models"></a>

### 2.9 Experimental and Preview AI Models *(renamed — formerly "AI Models in Preview")*

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → Experimental and preview AI models |
| **Applies to** | Copilot Studio, Microsoft 365 Copilot, Microsoft 365 |
| **Default State** | Model-specific; do not assume all preview models are Off. Models with provider data retention and certain Microsoft-hosted models are disabled by default |
| **Microsoft Docs** | [Manage preview AI models](https://learn.microsoft.com/copilot/implement/manage-preview-ai-models) |

**What it does:** Controls access to experimental and preview models for evaluation. Models can be hosted by Microsoft, supplied by a Microsoft subprocessor, or supplied by an independent processor. Preview status describes release readiness; it does not establish a model's hosting location or data-processing terms.

**Security/Compliance Relevance:** High for production reliability and change management. Availability and behavior may change without notice. Microsoft-hosted preview models remain covered by applicable Microsoft Product Terms, DPA, and enterprise commitments; subprocessor and independent-processor models require their respective terms review. Do not infer that every preview model sends data outside Microsoft or has failed a security review.

**Baseline Recommendation:** **Disabled for production tenants; enable only for defined innovation pilots with documented risk acceptance**

If previewing AI models is a business requirement, restrict access to a small named group (IT/AI governance team) via a security group, document the risk acceptance, and time-limit the enablement. Never enable preview models tenant-wide or for workflows involving regulated data.

---

### 2.10 AI Experiences Enabled by Usage-Based Billing

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → AI experiences enabled by usage-based billing |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | Do not assume Off; record the saved discovery choice during transition |
| **Lifecycle** | **Deprecated**; replacement is Access requests to usage-based billing experiences (1.16) |
| **Microsoft Docs** | [Discovery setting for AI experiences enabled by usage-based billing](https://learn.microsoft.com/copilot/implement/discovery-setting-ai-experiences) |

**What it does:** Controls whether users can discover AI experiences that rely on usage-based billing. It does **not** configure billing or authorize spending by itself. Usage-based billing setup overrides discovery for users assigned a spending policy.

**Security/Compliance Relevance:** Medium. Hiding an entry point is not a spending control. The December screenshot contains both this deprecated setting and its request-access replacement, so audit both during rollout without assuming one has already migrated the other.

**Baseline Recommendation:** **Limit discovery until governance is ready; control actual access through scoped spending policies**

In **Copilot → Cost Management**, configure the billing relationship and assign spending policies only to approved users/groups. Set supported spending limits and monitoring, name a cost owner, and review existing assignments when removing access. Separately configure who can request a policy in 1.16.

---

<a id="211-advanced-package-uploads"></a>

### 2.11 Advanced Package Uploads *(New — September 25, 2026)*

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → All settings → Advanced package uploads |
| **Applies to** | Microsoft 365 Copilot, Cowork |
| **Default State** | Earlier rollout notes recorded unconfigured/allow-all behavior. The current dedicated article does not state a shipped default; inspect and explicitly save the intended audience |
| **Rollout Timeline** | The September/October 2026 dates in earlier versions are historical. The setting remains editable; do not treat October 25 as a configuration lock |
| **Microsoft Docs** | [Manage advanced package uploads](https://learn.microsoft.com/copilot/manage/configure-copilot-advanced-package-uploads) |

**What it does:** Controls which users in the organization can upload **advanced** agent and plugin packages to Microsoft 365 Copilot and Cowork — including uploads made through the [Microsoft 365 Agents Toolkit](https://learn.microsoft.com/en-us/microsoftteams/platform/toolkit/agents-toolkit-fundamentals). Admins can choose to allow all users, restrict uploads to specific users or Microsoft Entra ID groups, or block advanced uploads entirely.

An **advanced package** is defined as either:
- A Declarative Agent that includes **actions** (not just instructions), or
- An **MCP server** package

A **basic package** — a Declarative Agent with instructions only and no actions — is **not** affected by this setting and can still be uploaded regardless of configuration here.

This setting applies only to packages uploaded by members of your organization. It does **not** affect agents built by Microsoft or third-party ISVs distributed through the Microsoft 365 app store / Integrated Apps.

**Security/Compliance Relevance:** High. Advanced packages (actions-capable Declarative Agents and MCP servers) can execute actions and access external systems on a user's behalf — a materially larger attack surface than instruction-only agents. Unrestricted self-service upload of advanced packages allows any user to introduce agents capable of taking actions against organizational data and connected systems, bypassing the same governance review that should apply to any other integration with write/action capability. This is directly related to the existing Agents governance guidance in section 2.6 — MCP servers in particular can bridge Copilot to arbitrary external tooling if not vetted.

**Baseline Recommendation:** **Restrict advanced package uploads to a named security group of vetted developers/IT staff; do not leave this unconfigured**

1. **Do not rely on the default.** Record the saved audience and select **No users** or **Specific users or groups** unless tenant-wide uploads are approved.
2. **Review now**, even if the setting was not configured during the original rollout. The October date has passed and is not a reason to leave access unchanged.
3. Restrict uploads to a defined Entra ID group (e.g., a Copilot/agent developer group) rather than allowing tenant-wide self-service.
4. Require any advanced package (actions-capable agent or MCP server) to go through the same review process as other Integrated Apps / Copilot Studio maker governance already established in section 2.6.
5. Document the chosen configuration (allow all / restrict / block) as part of the organization's AI agent governance policy, alongside the existing agent vetting process.

---

### 2.12 Fabric Data in Microsoft Copilot

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → Fabric data in Microsoft Copilot |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | **Enabled by default** for the Power BI grounding feature; verify the saved tenant audience |
| **Options** | No users / All users / Specific groups |
| **Microsoft Docs** | [Use Power BI data in Microsoft Copilot](https://learn.microsoft.com/copilot/manage/copilot-powerbi-copilot-chat) |

**What it does:** Controls Copilot grounding in Power BI reports and semantic models. The catalog says Fabric, but this is not blanket access to every Fabric workload or lakehouse. Existing Power BI permissions and applicable data security continue to govern access. The Fabric-side **Share Fabric data with your Microsoft 365 services** setting separately controls metadata discovery.

**Security/Compliance Relevance:** High. A Power BI semantic model can combine sensitive information previously held in separate source systems. Review report/model permissions, workspace roles, and row-level/object-level security before approving grounding. Do not treat OneLake permissions alone as the access boundary for Power BI reports and models.

**Baseline Recommendation:** **Check the existing audience now; restrict or disable pending a Power BI/Fabric access review**

Before approving access:
1. Inventory Fabric workspaces and confirm workspace role assignments follow least privilege
2. Review report/model sharing and any row-level/object-level security applied to sensitive semantic models
3. Confirm sensitivity labels are applied to Fabric items where supported
4. Engage the data platform/BI team — this is not a decision for the Microsoft 365 admin alone, mirroring the Dataverse guidance in section 2.7

Copilot query data is shared with Fabric for this integration and is subject to Fabric's commitments and Product Terms. Do not treat metadata-discovery settings as a substitute for the Copilot audience control or report/model access permissions.

---

### 2.13 Work IQ Data in Local Code Sessions (Frontier)

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → Work IQ data in local Code sessions (Frontier) |
| **Applies to** | Microsoft Copilot, Copilot Code |
| **Default State** | Organizational data is **Off for local Code sessions**, **On for cloud sessions**, per current Code admin guidance |
| **Microsoft Docs** | [Manage Copilot Code: feature controls](https://learn.microsoft.com/copilot/code/code-admin#control-which-features-are-available) |

**What it does:** Controls the use of Work IQ / Microsoft Graph organizational context, such as documents and email, while building artifacts in a local Copilot Code session. Local execution does not mean model inference or data retrieval happens offline.

**Security/Compliance Relevance:** Retrieved business context can become part of local files, generated code, logs, or repository content. Source permissions alone do not govern where generated output is later saved or published.

**Baseline Recommendation:** **Keep local Work IQ access disabled unless an approved pilot requires it**

Review this with execution location (3.5), GitHub connections (2.14), and automatic approval (3.6). If approved, require managed devices, review outbound destinations, and test that sensitive context is not copied into repositories or shared artifacts.

---

### 2.14 GitHub Account Connection in Code (Frontier)

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → GitHub account connection in Code (Frontier) |
| **Applies to** | Microsoft Copilot, Copilot Code |
| **Default State** | GitHub connection **Off**; the separate allowed-connection list defaults to **Both** GitHub.com and GitHub Enterprise |
| **Microsoft Docs** | [Manage Copilot Code](https://learn.microsoft.com/copilot/code/code-admin); [Work with GitHub in Copilot Code](https://learn.microsoft.com/copilot/code/code-github) |

**What it does:** Lets users link a GitHub account for repository workflows in Code, including cloning, commits, pushes, and draft pull requests. GitHub linking is optional for Code itself. Connection-type/domain policies are separate from the connection switch.

**Security/Compliance Relevance:** A linked account gives the workflow a route to source code and a publication destination. Personal repositories, broad repository authorizations, and organizational context copied into commits need explicit governance.

**Baseline Recommendation:** **Disabled unless required; approve organizational accounts and required GitHub services only**

Review the allowed GitHub connection types/domains, GitHub organization access, and repository permissions. Keep branch protection, secret scanning, and PR review in place. Enabling this does not enable Microsoft 365 sign-in or Work IQ access in GitHub Copilot CLI (1.15).

---

### 2.15 Azure DevOps Data in Microsoft Copilot

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → All settings → Azure DevOps data in Microsoft Copilot |
| **Applies to** | Microsoft Copilot |
| **Default State** | Not specified in the reviewed catalog documentation; inspect the tenant fly-out |
| **Microsoft Docs** | [Configure Copilot data access](https://learn.microsoft.com/copilot/implement/configure-copilot-admin-center#configure-data-access); [Remote Azure DevOps MCP Server](https://learn.microsoft.com/azure/devops/mcp-server/remote-mcp-server) |

**What it does:** Selects which users can use the available Azure DevOps integration. Microsoft's settings catalog directs admins to review the fly-out's data-sharing terms and links to the remote Azure DevOps MCP Server. Do not assume this switch automatically indexes all projects or configures an existing search connector.

**Security/Compliance Relevance:** Project data can include source code, work items, and release details. MCP integrations may also expose write actions; tool availability, OAuth scopes, and the user's Azure DevOps permissions are separate controls.

**Baseline Recommendation:** **Keep disabled or limited to an approved engineering pilot pending integration review**

Confirm the available audience choices and actual integration type. Review project/repository permissions and requested scopes; prefer read-only access where the workflow permits it. Do not treat the catalog's data-access wording as proof that all underlying tools are read-only.

---

### 2.16 Copilot Response Sharing

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → Copilot response sharing; current Learn instructions also use "Copilot sharing" |
| **Applies to** | Microsoft Copilot and supported Microsoft 365 app sharing experiences |
| **Default State** | Sharing **On** |
| **Microsoft Docs** | [Manage content sharing for Microsoft Copilot](https://learn.microsoft.com/copilot/manage/microsoft-copilot-manage-content-sharing) |

**What it does:** **Allow users to share Copilot responses** controls new sharing links for both entire sessions and individual responses, including their prompts. Source-file permissions remain unchanged, but the shared conversation itself can contain sensitive excerpts.

**Security/Compliance Relevance:** Sharing generated content is a separate disclosure decision from access to the source document. The screenshot mentions sensitivity-label restrictions; confirm the actual label options in the tenant rather than assuming this setting enforces every source label or DLP policy automatically.

**Baseline Recommendation:** **Disable new sharing until label handling, recipient access, and Purview audit behavior are tested**

Where sharing is approved, test confidential and unlabeled examples with intended recipients. Turning sharing off prevents new links and hides Share; it does not remove independent conversation copies already continued by recipients or recall manually copied/exported content. Review existing disclosures separately.

---

### 2.17 Recommendations for Microsoft Copilot Licensing

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Data access → Recommendations for Microsoft Copilot licensing, where available |
| **Applies to** | Copilot licensing recommendations and the Copilot readiness report |
| **Default State** | Not specified in the reviewed documentation; setting not visible in the supplied screenshot |
| **Permissions** | Viewing recommendations also requires permission to manage user licenses |
| **Microsoft Docs** | [Configure Copilot data access](https://learn.microsoft.com/copilot/implement/configure-copilot-admin-center#configure-data-access) |

**What it does:** Manages licensing recommendations based on eligible Microsoft 365 activity. The Copilot readiness report displays those recommendations. This is a documentation-only coverage addition, not evidence that the tenant exposes or has enabled the setting.

**Security/Compliance Relevance:** Usage-based recommendations can influence license allocation and expose employee activity information to report viewers. They do not replace a data-readiness assessment or approve a user's access.

**Baseline Recommendation:** **Review if present; limit report access and keep license assignment subject to normal approval**

---

## 3. Copilot Actions

Settings in this tab control what Copilot can generate or do in response to user prompts.

---

### 3.1 Copilot Image Generation

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Copilot actions → Copilot image generation |
| **Applies to** | Designer integrations across Microsoft 365 Copilot |
| **Default State** | Enabled |

**What it does:** When enabled, users can prompt Copilot to generate, design, and edit images using AI (powered by Microsoft Designer / DALL-E). Images can be added to M365 apps and Designer. When disabled, Copilot returns stock or brand images instead.

**Security/Compliance Relevance:** Medium. AI image generation can produce content that violates acceptable use policies, creates legal risk (copyright, deepfakes, inappropriate content), or generates material inconsistent with brand guidelines. Microsoft applies content safety filters, but organizational policies must address acceptable use of AI-generated imagery.

** Baseline Recommendation:** **Enable with acceptable use policy in place; consider disabling for regulated industries (financial services, healthcare, legal)**

If enabled, publish a clear acceptable use policy for AI-generated images. For organizations in highly regulated industries, or those where image content could be used in regulated communications, consider disabling this feature until content governance controls are established.

---

### 3.2 Copilot Video Generation

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Copilot actions → Copilot video generation |
| **Applies to** | Video content generated by AI across Microsoft 365 |
| **Default State** | Enabled (where licensed) |

**What it does:** Controls whether users can create AI-generated videos using Microsoft Copilot. This capability integrates with Microsoft tools (such as Clipchamp) to allow AI-assisted video creation from prompts or existing content.

**Security/Compliance Relevance:** Medium-to-high. AI video generation carries risks similar to image generation but amplified: deepfake potential, brand misuse, and generation of synthetic media featuring people. Additionally, video creation workflows may involve uploading proprietary media content to AI processing pipelines.

** Baseline Recommendation:** **Disable until acceptable use policies, legal review, and content governance controls are in place**

AI video generation is a newer, higher-risk capability than image generation. The potential for synthetic media misuse (deepfakes of executives, fabricated corporate announcements) warrants a conservative default. Enable only after documented acceptable use policies and legal review.

---

### 3.3 Copilot in Teams Meetings

| Field | Value |
|---|---|
| **Admin Location** | Shortcut to Microsoft Teams admin center (Teams meeting policies) |
| **Applies to** | Copilot in Microsoft Teams |
| **Default State** | `EnabledWithTranscript` is the documented policy default; inspect the policy assigned to each user |
| **Microsoft Docs** | [Copilot in Teams meetings and events](https://learn.microsoft.com/microsoftteams/copilot-teams-transcription) |

**What it does:** Sets or enforces the organizer's Copilot meeting option through the Teams meeting policy's `-Copilot` parameter:

| Policy value | Effect |
|---|---|
| `Enabled` | Defaults to Only during the meeting; organizer can choose During and after or Off |
| `EnabledWithTranscript` | Defaults to During and after the meeting and enforces that option |
| `EnabledWithTranscriptDefaultOn` | Defaults to During and after the meeting; organizer can choose Only during or Off |
| `Disabled` | Defaults to Off; organizer can still choose Only during or During and after |

**Security/Compliance Relevance:** High. `Enabled` is a default, not an enforced prohibition on saved transcripts. `Disabled` is not a hard tenant-wide block on Copilot. During-and-after use requires transcription to be started; the option alone is not proof that a transcript exists. Even with temporary speech-to-text and no saved transcript, prompts and responses can be retained under Purview policies.

**Baseline Recommendation:** **Use `Enabled` as the general-user default where appropriate; review transcription and retention separately**

Use `EnabledWithTranscriptDefaultOn` only where saved-transcript workflows are approved. Do not describe either recommendation as guaranteed transcript prevention or creation. Validate:
1. Retention policies for Teams transcripts are configured in Purview
2. eDiscovery and holds cover the relevant transcript and interaction records
3. Recording/transcription access and applicable meeting labels match policy
4. Employees have been informed that meeting content is captured

---

### 3.4 Agent Settings *(new Sep 2026)*

| Field | Value |
|---|---|
| **Admin Location** | Microsoft 365 admin center → Copilot → Agents → Settings (distinct page from Copilot → Settings → View all) |
| **Applies to** | Declarative Agents, Copilot Studio agents, and any AI agent surfaced through Microsoft 365 Copilot |
| **Default State** | Varies by control (see below) |

**What it does:** This is a dedicated governance page for AI agents, separate from both the "View all" settings catalog (Sections 1–4) and the Optimize scorecard (Section 0). It groups seven controls:

| Control | What it does | Baseline Recommendation |
|---|---|---|
| **Agent feedback sharing** | Controls whether agent usage feedback is shared with agent developers to help them improve agent quality and reliability | Disable for agents handling regulated/sensitive data; enable for low-risk internal productivity agents where developer feedback loops add value |
| **Agent Management Rules** | Set and run rules to manage or perform actions on agents (e.g., auto-disable, auto-tag, conditional publishing) | Define at least one rule requiring new agents to be reviewed before broad publishing; treat this as the enforcement layer behind Section 0.3's "Deploy agents to your organization" check |
| **Agent and plugin access** *(renamed — formerly listed as "Allowed agent types")* | Three independent checkboxes control which **publishers** of agents/plugins users can install: "Allow apps, agents, and plugins built by **Microsoft**," by **your organization**, and by **external publishers**. If external publishers is checked, a second choice appears: **"All external publishers"** or **"Only certified external publishers."** This is the control that determines whether a third-party-built agent (e.g., one built by Anthropic, another vendor, or any other outside developer) can be installed at all, and if so, whether it must be Microsoft-certified first. | Keep Microsoft and your-organization checked. If external publishers must be allowed, select **"Only certified external publishers,"** not "All external publishers" — the latter permits any outside developer's agent with no certification bar. Treat "All external publishers" as equivalent to allowing unreviewed third-party app consent. |
| **Policy template** | Create pre-set policies, rules, and allowlists for new AI agents | Build a template before broad agent rollout so every new agent inherits a consistent baseline instead of ad hoc configuration |
| **Sharing** | Manage who can share AI agents within the organization and which methods they can use | Restrict sharing to named groups initially; broad/anonymous sharing of agents is equivalent to broad app consent risk |
| **Tags** | Manage the tags admins and users can apply to agents; add descriptions, create new tags, or remove tags everywhere | Use tags to distinguish data sensitivity or review status (e.g., "Reviewed," "Pilot," "Restricted-Data") — low effort, high value for later audits |
| **User access** | Control which users or groups can interact with AI agents | Scope to a named pilot group before org-wide rollout; do not default to "all users" until Section 0.3's agent-access checklist items are green |

**Security/Compliance Relevance:** High. This page is the actual control surface behind several checks already flagged in [Section 0.3 (Workflow enablement)](#03-workflow-enablement) — "Allow agent access for users," "Allow access to agents built by your org/external providers/Microsoft," and "Deploy agents to your organization." Those Optimize-tab items report status; this page is where the underlying configuration actually lives. **Agent and plugin access specifically governs third-party/external agent builders** — if your tenant allows external publishers and has it set to "All external publishers," any outside developer's agent (including ones built with other AI platforms' tooling) can currently be installed with no Microsoft certification requirement. Check this setting directly rather than assuming it's restrictive.

** Baseline Recommendation:** **Configure User access and Agent and plugin access first (they gate everything else), then build a Policy template before any agent deployment, and treat Agent Management Rules as the ongoing enforcement/review mechanism.**

Sequence: (1) User access → scope to pilot group, (2) Agent and plugin access → Microsoft + your organization checked; if external publishers is enabled, set it to "Only certified external publishers," not "All external publishers," (3) Policy template → establish the baseline every new agent inherits, (4) Sharing → restrict to named groups, (5) Agent Management Rules → require review before publishing, (6) Tags → apply consistently for audit trail, (7) Agent feedback sharing → decide per data sensitivity.

---

### 3.5 Copilot Execution Location (Frontier)

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → Copilot execution location (Frontier) |
| **Applies to** | Microsoft Copilot, Copilot Code |
| **Default State** | Code admin guidance lists **On (cloud only)**, conditional on configured billing |
| **Microsoft Docs** | [Manage Copilot Code](https://learn.microsoft.com/copilot/code/code-admin) |

**What it does:** Controls whether Code agent sessions run locally, in the cloud, or both. The screenshot uses a broader Copilot label; the verified policy behavior here is the documented Code execution-location control.

**Security/Compliance Relevance:** Local execution introduces filesystem and command access on the endpoint. Cloud execution requires a review of the cloud runtime and its processing locations. Neither option, by itself, proves in-country inference or prevents context from reaching a model service.

**Baseline Recommendation:** **Allow only the execution mode approved for the pilot; do not enable both without reviewing both**

For local sessions, require managed devices and enforce the Code sandbox. Review outbound-host policy and access outside the selected project folder. Microsoft's device-policy guidance documents sandbox-required and allow-list-only outbound defaults; cloud sessions are not governed by those local sandbox policies. Pair this decision with Work IQ access (2.13) and auto-approve (3.6), then verify the effective runtime with a pilot user.

---

### 3.6 Automatic Approval in Copilot (Frontier)

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → Automatic approval in Copilot (Frontier) |
| **Applies to** | Microsoft Copilot, Copilot Code |
| **Default State** | Code's **Auto-approve setting is On**, meaning users can choose auto-approval |
| **Microsoft Docs** | [Manage Copilot Code: feature controls](https://learn.microsoft.com/copilot/code/code-admin#control-which-features-are-available) |

**What it does:** Controls whether users can let Code auto-approve permissions instead of confirming individual actions. Availability being On does not mean every user session is already running with automatic approval.

**Security/Compliance Relevance:** Removing confirmation gates reduces opportunities to catch an unintended command, external request, or file operation. Sandbox enforcement, access permissions, and audit records remain separate controls; auto-approval does not grant permission to bypass them.

**Baseline Recommendation:** **Disable automatic approval for the general population; keep explicit action confirmation**

If unattended workflows require auto-approval, approve a limited pilot only where the setting supports that scope. Document permitted actions, runtime isolation, destinations, and recovery procedures. Test a blocked action and a permitted action to confirm the policy applies; do not assume this Code control governs every agent's approval flow.

---

### 3.7 Build Apps in Copilot

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → Build apps in Copilot |
| **Applies to** | Cowork |
| **Default State** | **All users** can build apps, subject to licensing, Cowork access, and usage-based billing prerequisites |
| **Options** | All users / No users / Specific users and groups |
| **Microsoft Docs** | [Build apps in Copilot Cowork](https://learn.microsoft.com/copilot/cowork/cowork-build-apps) |

**What it does:** Controls who can create and edit interactive apps in Cowork. It is not the Copilot Studio maker control and does not disable app building in Code; Code availability must be governed separately.

**Security/Compliance Relevance:** Generated apps can contain business context, use connectors, and be shared. Maker permission is only one part of governance: data-source authorization, connector actions, publication, and app sharing also need review.

**Baseline Recommendation:** **Specific users and groups for approved makers; No users until app governance is ready**

Review app inventory, ownership, connectors, and sharing in Copilot Managed Runtime. Disabling creation/editing does not remove existing apps: users can still open, share, or delete apps they already built. To stop an existing app being used, use the app inventory's block control. Test recipient access to the actual data; do not assume creation restrictions revoke previously shared content.

---

### 3.8 Browser Use in Microsoft Copilot

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → Browser use in Microsoft Copilot (screenshot); current docs also describe Cowork settings and a separate remote-browser control |
| **Applies to** | Microsoft Copilot, Cowork |
| **Default State** | Cowork local browser use is **Off** by default. The reviewed remote-browser article does not state a shipped default; inspect each control |
| **Microsoft Docs** | [Cowork local browser](https://learn.microsoft.com/copilot/cowork/cowork-local-browser); [Copilot remote browser](https://learn.microsoft.com/copilot/manage/use-remote-browser-microsoft-copilot) |

**What it does:** Allows an agent to act on websites on a user's behalf. Public guidance distinguishes two environments:

| Environment | Access and control implications |
|---|---|
| **Local browser in Cowork** | Uses the user's Edge sign-ins, cookies, and sessions on their device. Configure the tenant browser control and applicable Edge policy, including `CopilotCoworkToolActionsEnabled`. |
| **Remote browser in Copilot** | Uses an isolated cloud-hosted Edge session, without automatically inheriting local tabs, cookies, or saved passwords. Configure remote-browser availability and website allow/block lists separately. |

**Security/Compliance Relevance:** Browser actions can submit forms, send information, or make changes in a signed-in service. This setting is separate from Bing web search (1.1), Edge sidebar availability (1.10), and Opal access (1.4). One switch must not be assumed to block all browser automation surfaces.

**Baseline Recommendation:** **Keep browser actions disabled until an approved pilot has website and action controls**

Open the tenant fly-out to establish which environment this catalog entry governs. For local browsing, review existing authenticated sessions and managed Edge restrictions. For remote browsing, configure approved sites and explicit exclusions. Require confirmation for sensitive actions and verify audit records with a test task. Local browser consent and remote browser consent are separate.

---

## 4. Other Settings

---

### 4.1 Copilot Custom Dictionary

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Other settings → Copilot custom dictionary |
| **Applies to** | Copilot in Microsoft Teams (meeting transcription) |
| **Default State** | No dictionary uploaded |

**What it does:** Allows admins to upload custom vocabulary files (proper nouns, technical jargon, product names, abbreviations) to improve Copilot's accuracy when transcribing Teams meetings. The dictionary helps Copilot correctly recognize organization-specific terminology.

**Security/Compliance Relevance:** Low. The dictionary file contains organizational vocabulary, not sensitive content. However, it should be treated as internal data and the upload process should follow change management practices.

** Baseline Recommendation:** **Configure for organizations with extensive technical or industry-specific vocabulary**

This is a quality-of-life setting. Upload a dictionary after piloting Teams meeting transcription to identify recurring mis-transcriptions. Review and update periodically as organizational vocabulary evolves.

---

### 4.2 Copilot Diagnostic Logs

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → Copilot feedback and diagnostic logs (December screenshot); Learn also uses "Copilot diagnostics logs" |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | Available to admins |

**What it does:** Allows administrators to submit Copilot diagnostic feedback logs to Microsoft on behalf of users who are experiencing issues and cannot submit logs themselves. Log data includes user prompts, generated responses, relevant content samples, and log files. When used, it temporarily overrides the user-level feedback policy.

**Security/Compliance Relevance:** Medium-to-high. Log submission sends actual user prompt data and AI responses (which may contain confidential organizational content) to Microsoft for diagnostic purposes. Admins must be aware that this action processes potentially sensitive data and should be used judiciously.

** Baseline Recommendation:** **Use only for active support incidents; document each use; communicate to affected user before submitting**

Establish an internal process requiring: (1) user awareness/consent before log submission, (2) Helpdesk ticket reference for each submission, and (3) a check that the prompts/responses in the logs do not contain classified or heavily regulated information before submitting.

The screenshot's description also covers user feedback. Review the policies for user-submitted feedback and content inclusion separately from admin diagnostic submission; do not assume the support workflow configures those policies. See [Manage Microsoft feedback for your organization](https://learn.microsoft.com/privacy/microsoft-365/feedback/feedback-manage).

---

### 4.3 Copilot AI Disclaimer

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → View all → Copilot AI disclaimer |
| **Applies to** | AI disclaimer integrated across Microsoft 365 (Word, Excel, PowerPoint, Outlook, OneNote, M365 Copilot app) |
| **Default State** | Off — must be explicitly enabled |

**What it does:** When enabled, displays the message "AI-generated content may be inaccurate" within supported M365 apps wherever Copilot has generated content. Admins can choose between standard or bold font for the disclaimer and optionally add a custom URL linking to their organization's internal AI policy.

Not displayed in: SharePoint, OneDrive, Whiteboard, or Forms.

**Security/Compliance Relevance:** Medium — primarily a governance and regulatory compliance control. Many industries and jurisdictions increasingly require disclosure of AI-generated content. Enabling this setting creates a user-facing acknowledgment that supports AI accountability frameworks (ISO 42001, EU AI Act obligations, etc.).

** Baseline Recommendation:** **Enable with bold font and a custom link to the organization's AI acceptable use policy**

This is a low-friction, high-value governance control. It reduces liability risk, manages user expectations about Copilot accuracy, and creates the foundation for AI literacy across the organization. Configuring a custom URL requires an internal AI policy page to exist — create one before enabling.

---

### 4.4 Copilot Connector Email Notification

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Other settings → Copilot connector email notification |
| **Applies to** | Microsoft 365 Copilot |
| **Default State** | Not shown in the screenshot; verify in the fly-out |

**What it does:** The current catalog description is "Allow Microsoft to send email notifications about issues with Microsoft 365 Copilot connectors." Verify who receives these messages and which notification choices the fly-out exposes. The screenshot does not establish an administrator-only audience or configurable mailbox routing.

**Security/Compliance Relevance:** Low — primarily an operational control. Timely notification of connector failures is relevant to security operations: a broken connector that was providing data for a Copilot agent or grounding response may silently degrade the quality or completeness of AI outputs. In environments where Copilot agents are in production use, connector health directly affects service reliability.

**Baseline Recommendation:** **Enable where appropriate after confirming recipients and message content**

Assign an operational owner for connector health and support requests. If the setting supports recipient configuration, use a monitored team address; do not assume that option exists. Keep operational monitoring separate from this user/email communication preference.

---

### 4.5 Custom Link for Blocked Microsoft Copilot App

| Field | Value |
|---|---|
| **Admin Location** | Copilot → Settings → Other settings → Custom link for blocked Microsoft Copilot app |
| **Applies to** | Microsoft Copilot app |
| **Default State** | No link configured by default |

**What it does:** Lets admins provide a custom URL that is shown to users when the Microsoft Copilot app is blocked for them (for example, by license assignment, Conditional Access, or an app-blocking policy). Instead of a generic "access denied" message, blocked users are directed to an organization-defined page — typically explaining why access was blocked and how to request it.

**Security/Compliance Relevance:** Low — this is a user communication and help-desk deflection control, not an access control itself. It does not change who is blocked; it only changes what blocked users see. Getting this right reduces confused help-desk tickets and gives the organization a controlled channel to communicate AI governance decisions (e.g., "Copilot is not yet available for your role — see the AI rollout plan").

**Baseline Recommendation:** **Configure with a link to an internal Copilot access/rollout FAQ page**

Point this at an internal page (e.g., intranet or SharePoint site) that explains the phased Copilot rollout, current eligibility criteria, and how to request early access or report an issue. This complements the readiness-gate approach already used for pinning and taskbar access (sections 1.2/1.3) by giving blocked users a clear, governed explanation rather than a dead end.

---

## 5. Summary Baseline Table

These are recommended choices, not observed tenant values. The 44 rows include all 39 screenshot settings, four previously documented entries absent from the screenshot, and one additional control documented by Microsoft Learn. Unknown defaults and rollout differences are called out in the individual sections.

| # | Setting | Category | Baseline | Security Recommendation | Priority | EU/EFTA Only |
|---|---|---|---|---|---|---|
| 1 | Web search for Microsoft 365 Copilot | User Access / Data Access | Enable with monitoring | ⚠️ Enable with caution — monitor for data leakage via grounded web results | Medium | No |
| 2 | Pin Microsoft 365 Copilot Chat | User Access | Enable post-governance readiness | ✅ Low risk — cosmetic setting, enable after governance controls are in place | Low | No |
| 3 | Pin Copilot apps to Windows taskbar | User Access | Enable post-governance readiness | ✅ Low risk — cosmetic setting, enable after governance controls are in place | Low | No |
| 4 | Opal (Frontier) | User Access | **Disabled** | 🔴 Restrict the experimental browsing agent to an approved pilot and permitted websites | High | No |
| 5 | **Flexible inferencing during peak load periods** | User Access | **Disabled** (Do not allow) for regulated orgs | 🔴 Disable — allows data processing outside tenant region; regulatory and sovereignty risk | **Critical** | **Yes** |
| 6 | Microsoft Copilot for Security | User Access | Configure audit in Security Copilot portal | ⚠️ Enable selectively — restrict to Security Operations team; configure audit logging | High | No |
| 7 | M365 Copilot self-service purchases | User Access | **Do not allow** | 🔴 Disable — prevents uncontrolled license sprawl and shadow AI adoption | High | No |
| 8 | Microsoft Copilot in admin centers | User Access | Approved admin workflows; scope/block current Admin agent in registry | ⚠️ Confirm privileged writes explicitly; maintain RBAC and workload auditing | High | No |
| 9 | Copilot Frontier | User Access | **Disabled** | 🔴 Disable — same risk profile as Opal; no production use without formal approval | High | No |
| 10 | Copilot in Edge | User Access | Configure Edge policy; enforce Entra sign-in | ⚠️ Enable with controls — enforce Entra sign-in to ensure Enterprise Data Protection applies | Medium | No |
| 11 | Copilot in Bing, Edge, and Windows | User Access | Enforce Entra sign-in for EDP | 🔴 Enforce Entra sign-in — without it, interactions are treated as consumer and not protected | High | No |
| 12 | Copilot pay-as-you-go billing | User Access | **Disable** unless scoped billing policy exists | 🔴 Disable — prevents unexpected cost exposure and uncontrolled consumption | High | No |
| 13 | People Skills in Microsoft Copilot | Data Access | Review current inferencing/visibility; disable or scope pending privacy approval | 🔴 Check now — inferencing is On for Copilot/Viva users after setup; not universally opt-in | High | No |
| 14 | Data security and compliance | Data Access | Complete all Purview readiness steps | 🔴 Must complete before Copilot rollout — oversharing is the #1 Copilot security risk | Critical | No |
| 15 | Copilot in Power Platform and Dynamics 365 | Data Access | Restrict makers; apply DLP policies | ⚠️ Restrict — limit maker access and enforce DLP policies to prevent data exfiltration | High | No |
| 16 | AI providers operating as Microsoft subprocessors | Data Access | Explicit approved provider audience; disable/scope pending review | 🔴 Anthropic is On for most commercial tenants; review EU/EFTA/UK December 9 access expansion | High | No |
| 17 | Agents | Data Access | Restrict to vetted agents only | 🔴 Restrict — only allow agents from a vetted and approved list; block third-party by default | High | No |
| 18 | Copilot image generation | Copilot Actions | Enable with acceptable use policy | ⚠️ Enable with policy — publish acceptable use guidelines to prevent misuse | Medium | No |
| 19 | Copilot video generation | Copilot Actions | **Disabled** until legal/governance review | 🔴 Disable — deepfake/IP risk; do not enable without legal sign-off | High | No |
| 20 | Copilot in Teams meetings | Copilot Actions | `Enabled` as general-user default where approved | ⚠️ This is not an enforced during-only restriction; review transcription and retention separately | Medium | No |
| 21 | Copilot custom dictionary | Other Settings | Configure for terminology-heavy orgs | ✅ Low risk — improves output accuracy; no security concerns | Low | No |
| 22 | Copilot feedback and diagnostic logs | Other Settings | Review feedback policies; limit admin diagnostic submissions to support cases | ⚠️ Submitted content can contain sensitive prompts/responses; review before sending | Medium | No |
| 23 | Copilot AI disclaimer | Other Settings | **Enable (Bold) + custom policy URL** | ⚠️ Supports user awareness; does not by itself establish legal compliance | High | No |
| 24 | Screen and camera sharing | Copilot Actions | Enable with acceptable use policy and user awareness | ⚠️ Review visual input and audit coverage; disabling this does not disable voice | Medium | No |
| 25 | Copilot Release preferences: General Availability | User Access | **General Availability (standard)** | ⚠️ Stay on GA — targeted/early release reduces security review window for new capabilities | Medium | No |
| 26 | Business Applications data in Work IQ available to Copilot *(renamed, formerly "Dataverse data available")* | Data Access | **On for all users by default** — restrict or disable pending Dataverse governance review | 🔴 **Check immediately** — default is All users, not Off as previously documented; Dataverse holds high-sensitivity business data; access control audit required | Critical | No |
| 27 | AI providers operating as independent processors *(renamed, formerly "AI providers for other large language models")* | Data Access | **Disabled** | 🔴 Disable — non-subprocessor providers operate outside Microsoft trust boundary; full legal/DPA review required | Critical | No |
| 28 | Experimental and preview AI models *(renamed, formerly "AI models in preview")* | Data Access | **Disabled** for production; approved evaluation groups only | 🔴 Release readiness and data-processing terms are separate; review each model | High | No |
| 29 | AI experiences enabled by usage-based billing | Data Access | Limit discovery during transition to replacement control | ⚠️ Deprecated discovery setting; actual access/spend is controlled by spending policies | Medium | No |
| 30 | Copilot connector email notification | Other Settings | **Enable** after confirming actual recipients/options | ✅ Operational communication; do not assume custom mailbox routing exists | Low | No |
| 31 | **Advanced package uploads** *(new Sep 2026)* | Copilot Actions | **Restrict to named security group** | 🔴 Inspect saved audience now; do not rely on historical defaults or expired deadlines | High | No |
| 32 | **Fabric data in Microsoft Copilot** *(new Sep 2026)* | Data Access | Restrict/disable pending Power BI/Fabric access review | 🔴 Check now — Power BI grounding is enabled by default; review report/model permissions | High | No |
| 33 | **Custom link for blocked Microsoft Copilot app** *(new Sep 2026)* | Other Settings | Configure with internal FAQ/rollout link | ✅ Low risk — improves user communication, no access control impact | Low | No |
| 34 | GitHub Copilot access (Frontier) | User Access | Restrict pending developer/Work IQ review | 🔴 Confirm fly-out options and default; separate CLI access from Code account linking | High | No |
| 35 | Access requests to usage-based billing experiences | User Access | Specific users/groups or No users with service-desk route | ⚠️ Requests default to All users; requests do not assign spending policies | Medium | No |
| 36 | Work IQ data in local Code sessions (Frontier) | Data Access | **Disabled** unless approved pilot needs it | 🔴 Local default is Off, cloud organizational data default is On; review output destinations | High | No |
| 37 | GitHub account connection in Code (Frontier) | Data Access | **Disabled** unless approved repository workflow needs it | 🔴 Review account and connection-type/domain policies; prevent publication to unapproved repositories | High | No |
| 38 | Azure DevOps data in Microsoft Copilot | Data Access | Disabled or approved engineering pilot | 🔴 Confirm integration/default; review project permissions and possible write tools | High | No |
| 39 | Copilot response sharing | Data Access | **Disabled** pending label/recipient tests | 🔴 Default On; disabling new sharing does not recall recipients' copies | High | No |
| 40 | Copilot execution location (Frontier) | Copilot Actions | Approved local or cloud mode only | 🔴 Code defaults to cloud-only with billing; local sandbox policies do not govern cloud sessions | High | No |
| 41 | Automatic approval in Copilot (Frontier) | Copilot Actions | **Disabled** for general users | 🔴 Code auto-approve availability defaults On; retain explicit action confirmation | High | No |
| 42 | Build apps in Copilot | Copilot Actions | Approved maker group only | 🔴 Default All users in Cowork; disabling creation does not block existing apps | High | No |
| 43 | Browser use in Microsoft Copilot | Copilot Actions | **Disabled** until scoped pilot is approved | 🔴 Review local authenticated sessions and remote-browser site policy separately | High | No |
| 44 | Recommendations for Microsoft Copilot licensing *(docs only; not observed)* | Data Access | Review if present; restrict report access | ⚠️ Recommendations do not approve license assignment or establish data readiness | Low | No |

---

---

## 6. Copilot Readiness Prerequisites Checklist

Before enabling Copilot broadly, confirm each of the following:

- [ ] Entra MFA enforced for all users (phishing-resistant MFA preferred for privileged accounts)
- [ ] Microsoft Purview Unified Audit Log enabled
- [ ] DSPM for AI onboarding completed in Purview portal
- [ ] Sensitivity labels deployed and applied to high-value content
- [ ] "Everyone except external users" sharing disabled at SharePoint tenant level
- [ ] SharePoint Advanced Management oversharing assessment completed
- [ ] Copilot interaction retention policies configured in Data Lifecycle Management
- [ ] Copilot AI disclaimer enabled with link to internal AI use policy
- [ ] Self-service purchase setting set to "Do not allow"
- [ ] Agent governance policy established (vetted agents list maintained)
- [ ] Teams meeting policy reviewed and Copilot transcript behavior configured
- [ ] AI acceptable use policy published and communicated to users
- [ ] Training completed for Copilot users (Microsoft Copilot adoption hub or equivalent)
- [ ] **Advanced package uploads** saved to a named security group or No users; current audience verified rather than relying on the historical October rollout deadline
- [ ] **Business Applications data in Work IQ available to Copilot** checked directly — default is **On for all users**, not off; restrict or disable pending Dataverse governance review
- [ ] **Agent and plugin access** reviewed — if external publishers are allowed, confirm it's set to "Only certified external publishers," not "All external publishers"
- [ ] **Fabric data in Microsoft Copilot** audience checked now (Power BI grounding is enabled by default); report/model permissions and Fabric metadata sharing reviewed separately
- [ ] **People Skills** inferencing and visibility reviewed for Copilot/Viva users and any E3/E5 expansion; privacy approval recorded
- [ ] **AI provider subprocessors** reviewed directly; approved audience explicitly saved, with EU/EFTA/UK Anthropic app-only/no-selection changes reviewed before **December 9, 2026**
- [ ] **Independent-processor and preview models** reviewed by model and terms; ordinary provider approval not reused for models with provider data retention
- [ ] **GitHub Copilot access (Frontier)** fly-out captured; Microsoft 365 sign-in, Work IQ authorization, terms, and billing tested for the approved pilot
- [ ] **Work IQ data in local Code sessions** deliberately enabled or disabled; generated-file and repository disclosure risks reviewed
- [ ] **GitHub account connection in Code** and allowed connection types/domains reviewed; repository access kept separate from CLI sign-in
- [ ] **Azure DevOps data** audience and integration type recorded; OAuth scopes, project permissions, and any write tools reviewed
- [ ] **Copilot execution location** deliberately chosen; local sandbox and outbound-host policies tested where local execution is allowed
- [ ] **Automatic approval in Copilot** disabled for general users, or a scoped exception documented and tested
- [ ] **Build apps in Copilot** restricted to approved makers; existing apps and sharing reviewed separately
- [ ] **Browser use** local/remote controls identified, approved sites recorded, and sensitive-action approval/audit behavior tested
- [ ] **Copilot response sharing** reviewed, including available label options, recipient access, new-link blocking, and existing-copy limitations
- [ ] **Usage-billing discovery** transition reviewed; access-request audience and actual spending-policy assignments configured separately
- [ ] **Microsoft 365 Admin agent** deployment/blocking decision recorded; privileged confirmation and workload audit behavior verified
- [ ] **[EU/EFTA only]** Flexible inferencing setting audited and documented — default changed to **On** April 17, 2026; disable for regulated industries unless DPO/legal has approved cross-boundary processing with documented transfer mechanism

---

## 7. References

- [Configure Microsoft Copilot settings in the Microsoft 365 admin center](https://learn.microsoft.com/copilot/implement/configure-copilot-admin-center)
- [Business Applications in Work IQ default settings](https://learn.microsoft.com/power-platform/admin/business-applications-work-iq/default-settings#cascading-control-settings)
- [Configure a secure and governed foundation for Microsoft 365 Copilot](https://learn.microsoft.com/copilot/microsoft-365/configure-secure-governed-data-foundation-microsoft-365-copilot)
- [Microsoft Purview data security and compliance protections for generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)
- [Data, privacy, and security for Microsoft 365 Copilot](https://learn.microsoft.com/copilot/microsoft-365/microsoft-365-copilot-privacy)
- [Turn on AI disclaimers in Microsoft 365 Copilot](https://learn.microsoft.com/copilot/microsoft-365/microsoft-365-ai-disclaimers)
- [Get started with Opal in Microsoft 365 Copilot](https://learn.microsoft.com/copilot/microsoft-365/opal-settings-manage)
- [Manage agents in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-copilot-agents-integrated-apps)
- [Manage advanced package uploads](https://learn.microsoft.com/copilot/manage/configure-copilot-advanced-package-uploads)
- [Agents for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agents-overview)
- [Microsoft 365 Agents Toolkit Overview — Teams](https://learn.microsoft.com/en-us/microsoftteams/platform/toolkit/agents-toolkit-fundamentals)
- [Manage Microsoft 365 Copilot in Teams meetings and events](https://learn.microsoft.com/en-us/microsoftteams/copilot-teams-transcription)
- [Flex routing (EU and EFTA) — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-flex-routing)
- [Flex Routing Dilemma for European Copilot Customers — Office 365 IT Pros](https://office365itpros.com/2026/04/07/flex-routing-copilot-europe/)
- [EU Data Boundary countries and datacenter locations](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn#eu-data-boundary-countries-and-datacenter-locations)
- [Ongoing partial data transfers — EU Data Boundary](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-ongoing-partial-transfers)
- [Manage Copilot Code for your organization (Frontier)](https://learn.microsoft.com/copilot/code/code-admin)
- [Work with GitHub in Copilot Code (Frontier)](https://learn.microsoft.com/copilot/code/code-github)
- [Connect GitHub Copilot CLI to Work IQ](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/quickstart/github-copilot-cli)
- [Access requests to usage-based billing experiences](https://learn.microsoft.com/copilot/implement/request-access-usage-based-billing-experiences)
- [Deprecated discovery setting for AI experiences enabled by usage-based billing](https://learn.microsoft.com/copilot/implement/discovery-setting-ai-experiences)
- [Claude models from Anthropic in Microsoft Online Services](https://learn.microsoft.com/copilot/implement/connect-to-ai-subprocessor)
- [EU/EFTA/UK Claude app-only setting and December 9, 2026 changes](https://learn.microsoft.com/copilot/implement/copilot-anthropic-apps)
- [Manage preview AI models](https://learn.microsoft.com/copilot/implement/manage-preview-ai-models)
- [People Skills privacy, sharing, and access controls](https://learn.microsoft.com/copilot/manage/people-skills-sharing-inferencing-controls)
- [People Skills library and license-specific inferencing controls](https://learn.microsoft.com/copilot/manage/people-skills-manage-skills-library)
- [Use Power BI data in Microsoft Copilot](https://learn.microsoft.com/copilot/manage/copilot-powerbi-copilot-chat)
- [Manage content sharing for Microsoft Copilot](https://learn.microsoft.com/copilot/manage/microsoft-copilot-manage-content-sharing)
- [Build apps in Copilot Cowork](https://learn.microsoft.com/copilot/cowork/cowork-build-apps)
- [Use the local browser with Copilot Cowork](https://learn.microsoft.com/copilot/cowork/cowork-local-browser)
- [Use a remote browser with Microsoft Copilot](https://learn.microsoft.com/copilot/manage/use-remote-browser-microsoft-copilot)
- [Set up the remote Azure DevOps MCP Server](https://learn.microsoft.com/azure/devops/mcp-server/remote-mcp-server)
- [Use Microsoft 365 Admin agent](https://learn.microsoft.com/copilot/manage/copilot-ai-admin-agent)
- [Manage Microsoft feedback for your organization](https://learn.microsoft.com/privacy/microsoft-365/feedback/feedback-manage)
