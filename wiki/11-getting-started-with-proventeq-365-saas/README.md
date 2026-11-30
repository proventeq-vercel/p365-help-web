---
title: "Getting Started with Proventeq 365 SaaS"
description: "Onboard your organization or start a trial in the Proventeq-hosted Proventeq 365 SaaS environment."
---

# Getting Started with Proventeq 365 SaaS

This guide explains how to onboard your organization to the Proventeq-hosted Proventeq 365 SaaS environment, including for a trial. Proventeq hosts the environment; you do not need to deploy the application into your own Azure environment.

## Before You Begin

You will need:

- A Microsoft 365 organization with a Microsoft Entra ID tenant.
- A work account in that tenant to nominate as your Proventeq 365 tenant administrator. This person will be the initial administrator for your organization in Proventeq 365. Use the account they will sign in with; personal Microsoft accounts cannot be used.
- A Microsoft Entra Global Administrator for the same tenant who can review and grant the requested application permissions. This can be the nominated administrator or a different person in your organization.
- The ability to sign in to Microsoft and access [Proventeq 365](https://proventeq365.proventeq.com) in a browser. Your organization's sign-in, multifactor authentication, and access policies apply.
- Any internal security or application approval required by your organization before granting tenant-wide permissions.

You do not need to provide Proventeq with administrator passwords, multifactor authentication codes, or access to your administrator account. The Global Administrator signs in to Microsoft and grants consent directly.

## How Onboarding Works

### 1. Request Access

Email [proventeq365.support@proventeq.com](mailto:proventeq365.support@proventeq.com) to request onboarding or a trial. Include:

- Your organization name.
- The work email address of the person you want to nominate as your initial Proventeq 365 tenant administrator.
- Whether you are requesting a trial or another type of access, and any relevant requirements or questions.

For example:

> **Subject:** Proventeq 365 SaaS onboarding request
>
> Hello Proventeq team,
>
> Please onboard our organization to the Proventeq 365 SaaS environment for a trial.
>
> Organization: [organization name]  
> Initial Proventeq 365 tenant administrator: [work email address]
>
> Please let us know the next steps and any information you need.

Send the email address only. Do not send passwords, authentication codes, or other credentials.

### 2. Proventeq Prepares Your Tenant

The Proventeq team uses the nominated work email address to identify your Microsoft Entra tenant and register your initial administrator in the existing SaaS environment. The team will then share an administrator consent link and coordinate any remaining setup with you.

### 3. Your Global Administrator Reviews and Grants Consent

Ask a Microsoft Entra Global Administrator for your organization to:

1. Open the consent link provided by the Proventeq team.
2. Sign in with their own Global Administrator account for the tenant being onboarded.
3. Check that the correct organization and application are shown, and review the permissions requested by Microsoft.
4. Grant consent only after your organization's required review and approval.
5. Let the Proventeq team know when consent has been granted, or contact them if there is an error or the request is declined.

The consent request authorizes the Proventeq application to access your organization's Microsoft 365 resources according to the permissions displayed. Depending on the configured permission profile, permissions can include broad application-level access to Microsoft 365 data and the ability to make changes, for example to SharePoint sites or Microsoft 365 groups. Review the actual consent screen carefully and ask the Proventeq team for clarification or a current permission list before approving. See [SaaS mode permissions](../12-deployment-prerequisites/04-entra-app-registration.md#saas-mode-permissions) for the Read-only and Read-write permission lists, including [Platform daemon: Read-write mode](../12-deployment-prerequisites/04-entra-app-registration.md#platform-daemon-read-write-mode). Additional consent may be needed if requested permissions change later.

Consent is not the same as completing onboarding. After consent, the Proventeq team will complete or verify the tenant setup and let you know when you can sign in.

### 4. Sign In

Once the Proventeq team confirms that setup is ready:

1. Go to [https://proventeq365.proventeq.com](https://proventeq365.proventeq.com).
2. Sign in with the nominated administrator's work account in the onboarded tenant.
3. Complete any Microsoft sign-in prompts required by your organization.

The nominated administrator can then work with the Proventeq team on the next steps for the trial or agreed use of the service, including any workspace and user access setup. Available capabilities and trial arrangements should be confirmed with the Proventeq team.

## Common Questions

### Does Proventeq need our Global Administrator password?

No. Share the nominated administrator's email address, not their credentials. Your Global Administrator signs in and grants consent directly through Microsoft.

### Must the nominated administrator also be a Global Administrator?

No. The person nominated as the initial Proventeq 365 tenant administrator and the Microsoft Entra Global Administrator who grants consent can be different people, provided both belong to the tenant being onboarded.

### What if consent is successful but I cannot sign in?

First, make sure the Proventeq team has confirmed that setup is ready and that you are using the nominated work account in the correct tenant. Check any Microsoft sign-in or access-policy message. If the problem continues, contact [proventeq365.support@proventeq.com](mailto:proventeq365.support@proventeq.com) with your organization name, the account email address, the time of the issue, and the error message or a screenshot. Do not include passwords or authentication codes.

### What if we cannot approve the requested permissions?

Do not grant consent until your organization has completed its review. Contact the Proventeq team to discuss the requested permissions and your requirements. Some functionality or onboarding steps may not work without the required consent.

## Support

For onboarding, trial, consent, or sign-in questions, contact [proventeq365.support@proventeq.com](mailto:proventeq.support@proventeq.com).