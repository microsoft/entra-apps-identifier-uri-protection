---
ai-usage: ai-assisted
---

# Identifier URI protection scripts (obsolete)

> [!IMPORTANT]
> The scripts in this repository are obsolete. Use [Application policies in the Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView) instead. You don't need to clone this repository, install PowerShell modules, or run these scripts to check policy status, enable or disable restrictions, or manage exceptions.

The scripts remain available for historical reference. For current configuration instructions, use [Configure app management policies](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies) and select the **Microsoft Entra admin center** tab.

## Mitigation overview

Identifier URI restrictions help prevent insecure application configurations. Manage them under **Entra ID** > **Enterprise apps** > **Application policies** > **Identifier URI restrictions**:

- **Block identifier URIs without unique tenant identifiers** corresponds to `uriAdditionWithoutUniqueTenantIdentifier`, which requires secure URI formats.
- **Block custom identifier URIs** corresponds to `nonDefaultUriAddition`, which requires the default URI formats.

## Prerequisites

Review the [app management policy prerequisites](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#prerequisites) for the required administrator roles. Caller exceptions require [additional roles](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#grant-an-exception-to-a-user-or-service).

## Check if the protection is enabled

1. Open [Application policies in the Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView).
1. Under **Identifier URI restrictions**, select **Block identifier URIs without unique tenant identifiers**.
1. Review **Status**, **Applies to**, any exclusions, and **Only apply to apps created after** to understand whether the policy is on and which apps it covers.

If **Mode** is shown, **Enforce mode (block operations)** enforces the restriction, while **Report mode (log but don't block)** only logs operations.

To check the more restrictive policy, select **Block custom identifier URIs** instead.

## Disable the protection (**Not Recommended**)

In [Application policies](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView), select the restriction, set **Status** to **Off**, and save your changes.

Disabling the protection is **not recommended**. Prefer a scoped exception for a blocked business scenario. No script is required.

## Enable the protection

Follow the **Microsoft Entra admin center** instructions to [enable a restriction for all applications](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#enable-a-restriction-for-all-applications). Select **Block identifier URIs without unique tenant identifiers** for the primary protection, or **Block custom identifier URIs** for the more restrictive policy.

## What to expect

See [Restrictions on identifier URIs of Microsoft Entra applications](https://learn.microsoft.com/entra/identity-platform/identifier-uri-restrictions) for policy behavior, developer guidance, and the more restrictive policy.

### Secure formats

See the [secure identifier URI patterns](https://learn.microsoft.com/entra/identity-platform/identifier-uri-restrictions#secure-patterns) on Microsoft Learn.

## How to grant exemptions

Use the **Microsoft Entra admin center** instructions linked below. Select the identifier URI restriction you want to manage in **Application policies**. Prefer an exception scoped to the app that needs it.

### Grant an app an exemption

Follow [Grant an exception to an application](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#grant-an-exception-to-an-application). In the selected restriction, use **All applications with exclusions** and **Excluded apps**.

### Grant a user, service, or process an exemption

Follow [Grant an exception to a user or service](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-app-management-policies#grant-an-exception-to-a-user-or-service), including its additional role requirements. Use **All applications with exclusions** and **Excluded callers**.

Caller exceptions apply to operations performed by that user or service principal, rather than just one target app. Keep exceptions scoped to trusted scenarios.
