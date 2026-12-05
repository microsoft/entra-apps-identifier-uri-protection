---
ai-usage: ai-assisted
---

# Enable alternate identifier URI restriction

> [!IMPORTANT]
> The scripts in this repository are obsolete. Use [Application policies in the Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView) instead. You don't need to download or run these scripts.

The `nonDefaultUriAddition` restriction is named **Block custom identifier URIs** in the admin center. Find it under **Entra ID** > **Enterprise apps** > **Application policies** > **Identifier URI restrictions**.

## Prerequisites

Review the [app management policy prerequisites](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#prerequisites).

## Check if the protection is enabled

Open [Application policies](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView) and select **Block custom identifier URIs**. Review **Status**, **Applies to**, any exclusions, and **Only apply to apps created after**.

If **Mode** is shown, **Enforce mode (block operations)** enforces the restriction, while **Report mode (log but don't block)** only logs operations.

## Disable the protection

Select **Block custom identifier URIs**, set **Status** to **Off**, and save your changes. Disabling the protection is **not recommended**. Prefer a scoped exception for a blocked business scenario.

## Enable the protection

Follow the **Microsoft Entra admin center** instructions to [enable a restriction for all applications](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#enable-a-restriction-for-all-applications), selecting **Block custom identifier URIs**.

## What to expect

See [Additional security settings](https://learn.microsoft.com/entra/identity-platform/identifier-uri-restrictions#additional-security-settings) for the restriction's behavior and accepted URI formats.

### Impact on developers in your tenant

See [Guidance for developers](https://learn.microsoft.com/entra/identity-platform/identifier-uri-restrictions#guidance-for-developers).

### Impact on scripts and services that modify Entra apps

Services that create or update applications can also be affected by this restriction. Review [identifier URI restrictions](https://learn.microsoft.com/entra/identity-platform/identifier-uri-restrictions) and update affected workflows to use secure configurations. If needed, use the admin center to grant a scoped exception.

## How to grant exemptions

Use the **Microsoft Entra admin center** instructions linked below. Select **Block custom identifier URIs** when following them.

### Grant an app an exemption

Follow [Grant an exception to an application](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#grant-an-exception-to-an-application). Use **All applications with exclusions** and **Excluded apps**.

### Grant a user, service, or process an exemption

Follow [Grant an exception to a user or service](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#grant-an-exception-to-a-user-or-service), including the additional role requirements. Use **All applications with exclusions** and **Excluded callers**.

Caller exceptions apply to operations performed by that user or service principal. Limit them to trusted scenarios. Don't grant caller exceptions to services or processes that accept identifier URI values as input.
