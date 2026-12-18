---
title: Retirement of Microsoft 365 Legacy developer subscriptions
description: Learn what's changing for legacy Microsoft 365 developer subscriptions, when it happens, and how to set up a new subscription and move your work.
ms.date: 12/17/2026
ms.localizationpriority: high
---

# Retirement of Microsoft 365 Legacy developer subscriptions

The Microsoft 365 Developer Program is retiring legacy developer subscriptions (sandboxes). If your subscription is labeled **Legacy sandbox** on your [Developer Program dashboard](https://developer.microsoft.com/microsoft-365/profile), this article explains what's changing, when it happens, and what you can do. Some subscriptions linked to Visual Studio subscriptions acquired through Volume Licensing are temporarily exempt. For details, see [I have a Visual Studio subscription. Is my subscription being retired?](#i-have-a-visual-studio-subscription-is-my-subscription-being-retired)

## About this change

### Which subscriptions are affected?

Your subscription is affected if it's labeled **Legacy sandbox** on your Developer Program dashboard, unless it qualifies for the temporary Volume Licensing exemption described below. The label alone doesn't determine whether your subscription qualifies for that exemption. Instant sandboxes with add-on purchases enabled aren't affected. Please note that this change doesn't affect your Developer Program membership.

> [!IMPORTANT]
> This retirement applies only to your legacy free Microsoft 365 E5 developer subscription. Subscriptions you purchased separately for the same tenant, such as subscriptions bought through the Microsoft 365 admin center, continue to be billed and renewed under their own terms and aren't canceled by this retirement. For details, see [What happens to subscriptions or licenses I purchased separately?](#what-happens-to-subscriptions-or-licenses-i-purchased-separately)

![Developer Program dashboard - Legacy sandbox](images/legacy-sandbox-label.png)

<a name="i-have-a-visual-studio-subscription-why-is-my-subscription-being-retired"></a>

### I have a Visual Studio subscription. Is my subscription being retired?

It depends on your current eligibility, how the linked Visual Studio subscription was acquired, and whether a supported replacement path is available:

- **Volume Licensing:** A temporary exemption currently applies if your Visual Studio subscription was acquired through Volume Licensing and you don't yet have a supported way to set up a replacement developer subscription. To qualify, the Visual Studio subscription linked to your developer subscription must be active and assigned to you. A Volume Licensing purchase alone doesn't guarantee an exemption. Existing eligibility requirements and program terms still apply.
- **Other channels, such as retail or Azure:** Your legacy developer subscription is affected by this retirement. If you're still eligible, you can set up a new subscription, which supports add-on purchases.

If your Visual Studio subscription expires, is canceled, or is no longer assigned to you and you no longer qualify for Developer Program benefits, your developer subscription follows the [standard expiration timeline](microsoft-365-developer-program-faq.yml#what-happens-if-my-visual-studio-subscription-expires-).

If you're unsure how your Visual Studio subscription was acquired, sign in to [Visual Studio subscriptions](https://my.visualstudio.com/subscriptions) to see the subscriptions assigned to you, or check with your subscription administrator or [Visual Studio subscriptions support](https://my.visualstudio.com/gethelp). If you're still not sure whether the exemption applies to you, see [Where can I get help?](#where-can-i-get-help)

For details about linking your subscriptions, see [Join the Microsoft 365 Developer Program with a Visual Studio Professional or Enterprise subscription](join-with-visual-studio.md).

The remaining retirement and migration guidance in this article applies to subscriptions affected by this retirement, including Volume Licensing-linked subscriptions that no longer meet the eligibility requirements.

### What happens to my legacy developer subscription?

- **If you are eligible for a new subscription** \[See eligibility here [Welcome to the Microsoft 365 Developer Program \| Microsoft Learn](microsoft-365-developer-program.md)\], your legacy subscription receives one final 60-day renewal. When it’s applied, we’ll email you, and your Developer Program dashboard will show the expiry date. Before the expiration date, create a new developer subscription from your dashboard and move anything you want to keep.

- **If you’re no longer eligible:** your legacy subscription won’t be renewed. It expires at the end of its current term.

- After expiry, services that rely solely on your legacy E5 developer licenses enter a 30-day read-only/data-recovery period. Your legacy E5 developer subscription and data dependent solely on its licenses are then permanently deleted.

The following timeline applies to your legacy free Microsoft 365 E5 developer subscription if it receives its final 60-day renewal. If it isn't renewed, it expires at the end of its current term and then follows the same read-only and deletion periods. For separately purchased subscriptions, see [What happens to subscriptions or licenses I purchased separately?](#what-happens-to-subscriptions-or-licenses-i-purchased-separately)

| When | What happens | What you should do |
|----|----|----|
| Day 0 (You're notified) | Your subscription gets its final 60-day renewal. | Check the expiry date on your Developer Program dashboard. |
| Days 0–60 | Your legacy subscription stays active. | Move your work to your new subscription (if eligible). |
| Day 60 | Your legacy subscription expires. | Finish copying out anything you want to keep. |
| Days 60–90 | Services that rely solely on the expired E5 developer licenses enter the read-only/data-recovery period. Access provided by other valid, appropriately assigned licenses isn't affected by this retirement. | Back up anything you still need. |
| Day 90 | Your legacy E5 developer subscription and data dependent solely on its licenses are permanently deleted. | Deleted data can't be recovered after this date. |

### What happens to subscriptions or licenses I purchased separately?

This retirement doesn't cancel subscriptions you purchased separately. Services and associated data that depend solely on the retiring E5 developer licenses follow the retirement schedule unless the affected users and workloads have other qualifying licenses assigned. A separately purchased subscription or add-on doesn't necessarily provide all required licenses. To continue using services such as Exchange Online, SharePoint, and Teams, make sure the affected users and workloads have licenses that provide the required access before the E5 developer subscription expires. Add-ons might also require a qualifying base license.

Purchased licenses can't be transferred to your new developer sandbox. If you want to use a purchased subscription in your new sandbox, purchase it there separately and cancel the subscription in your old tenant when you no longer need it. Purchasing again doesn't transfer your existing data or settings.

> [!CAUTION]
> Before you cancel a paid subscription in your old tenant, make sure you've copied out everything you want to keep that depends on that subscription. Refund eligibility depends on the applicable cancellation window and purchase terms. For details, see [Cancel your Microsoft business subscription](/microsoft-365/commerce/cancel-your-subscription).

### Can I extend, convert, or transfer my legacy subscription?

No. A legacy subscription can't be converted to a subscription with add-on purchases enabled, and its benefits can't be transferred to another subscription. It also can't be renewed again, unless it qualifies for the temporary [Volume Licensing exemption](#i-have-a-visual-studio-subscription-is-my-subscription-being-retired). To keep developing, you’ll have the option to set up a new tenant within the 60-day window, if you’re eligible. For eligibility details, see [Microsoft 365 Developer Program FAQ \| Microsoft Learn](microsoft-365-developer-program-faq.yml#who-qualifies-for-a-microsoft-365-e5-developer-subscription-).

## Set up a new subscription

### Am I eligible for a new subscription?

For the full eligibility details, see [Microsoft 365 Developer Program FAQ \| Microsoft Learn](microsoft-365-developer-program-faq.yml#who-qualifies-for-a-microsoft-365-e5-developer-subscription-).

### How do I set up a new subscription?

If you're eligible, you can set up a free Microsoft 365 E5 developer subscription with 25 user licenses. It's provisioned as an instant sandbox with sample data, and it supports add-on purchases such as Microsoft 365 Copilot licenses. For detailed steps, see [Set up a Microsoft 365 developer sandbox subscription \| Microsoft Learn](microsoft-365-developer-program-get-started.md).

### Why do I need a billing account to set up the new subscription?

A billing account is required to set up a new sandbox. It's used to verify your identity and to enable optional purchases. You won't be charged for the sandbox itself. For requirements, see [Configure billing details](microsoft-365-developer-program-get-started.md#step-2-configure-billing-details).

### Can I set up the new subscription before my legacy one expires?

Yes. If you're eligible, you will have the option to create a new subscription within that 60-day window. Setting up early gives you the most time to move your work.

### Can I keep using my legacy subscription while I set up the new one?

Yes. Your legacy subscription remains active until its expiry date, which is shown on your Developer Program dashboard. You can set up the new subscription and move your work across before then. Nothing transfers automatically: your new subscription has a new domain name and doesn't include any data or settings from your legacy subscription.

## Move your work

### What should I move before my subscription is deleted?

Services and associated data that depend solely on the retiring E5 developer licenses follow the retirement schedule unless the affected users and workloads have other qualifying licenses assigned. You're responsible for copying out anything you want to keep. Separately purchased subscriptions aren't canceled by this retirement, but they don't transfer to your new sandbox. If you're moving to a new developer sandbox, it's a separate tenant with a new domain name and tenant ID, so plan to re-create or redeploy your work rather than copy it across directly. Check these items:

- **Apps and registrations:** Microsoft Entra app registrations (client IDs, secrets, certificates, redirect URIs, and API permissions), Teams app packages, SharePoint Framework (SPFx) solutions, Office add-ins, Copilot agents, and bot registrations. Register and deploy them again in your new subscription, then grant admin consent.

- **Code and configuration:** source code, scripts, environment settings, and CI/CD pipelines that reference your old tenant ID, domain name, app IDs, or user accounts.

- **Power Platform solutions:** [export your Power Apps, Power Automate flows, and Dataverse customizations as solutions](/power-apps/maker/data-platform/export-solutions), then import them and re-create connections in your new subscription.

- **Content:** files, SharePoint sites and lists, OneDrive content, and Teams channels and files that you need for testing.

- **Mail and calendars:** any test mailboxes or calendar data you rely on.

- **Users, groups, and settings:** test users, groups, licenses, and admin or security settings that your solutions depend on. Your new subscription includes its own sample users and data.

For guidance, see how to [migrate mailboxes across tenants](/microsoft-365/migration/cross-tenant-mailbox-migration) and how to [migrate content to Microsoft 365](/sharepointmigration/migrate-to-sharepoint-online). Most developers find it simpler to export what they need and redeploy it, because cross-tenant migration tools can require additional licenses.

### What if I'm not eligible for a new subscription?

Your legacy subscription is retired on the same schedule, and there's no replacement subscription. Copy out anything you want to keep before your deletion date. To keep developing, you can get a sandbox through a Visual Studio Professional or Enterprise subscription or an eligible partner program or use a Microsoft 365 trial or paid plan.

For eligibility details, see [Microsoft 365 Developer Program FAQ \| Microsoft Learn](microsoft-365-developer-program-faq.yml#who-qualifies-for-a-microsoft-365-e5-developer-subscription-).

## After deletion

### Can a deleted subscription be restored?

No. Deletion of your legacy E5 developer subscription and data dependent solely on its licenses is permanent and can't be reversed by you or by Microsoft. If you're eligible, you can set up a new subscription, but it won't include any of your previous data.

### Where can I get help?

**Checking whether the Volume Licensing exemption applies to you:** First confirm how your Visual Studio subscription was acquired and that it's active and assigned to you. Sign in to [Visual Studio subscriptions](https://my.visualstudio.com/subscriptions), or contact your subscription administrator or [Visual Studio subscriptions support](https://my.visualstudio.com/gethelp). If your subscription was acquired through Volume Licensing and you're still not sure whether the exemption applies, email [dxipsup@microsoft.com](mailto:dxipsup@microsoft.com). Include your Developer Program sign-in email, your sandbox domain (it ends in .onmicrosoft.com), and how your Visual Studio subscription was acquired.

**Setting up a new subscription:** If you have trouble setting up a new subscription, see the troubleshooting section of [Set up a Microsoft 365 developer sandbox subscription \| Microsoft Learn](microsoft-365-developer-program-get-started.md).

### Which terms apply?

Your use of the program, including your developer subscription, is governed by [Terms and conditions \| Microsoft Learn](terms-and-conditions.md).

## Related content

- [Microsoft 365 Developer Program FAQ \| Microsoft Learn](microsoft-365-developer-program-faq.yml)

- [Set up a Microsoft 365 developer sandbox subscription \| Microsoft Learn](microsoft-365-developer-program-get-started.md)

- [Terms and conditions \| Microsoft Learn](terms-and-conditions.md)
