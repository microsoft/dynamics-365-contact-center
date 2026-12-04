# Dynamics 365 Contact Center workspace in Salesforce

Embed Dynamics 365 Contact Center workspace (CCW) in your Salesforce Lightning app so representatives can work with Contact Center alongside Salesforce records.

The package adds the Salesforce workspace container. The workspace remains hosted by Microsoft; configure the container with your Dynamics 365 organization and regional workspace URLs.

## Released package

> [!NOTE]
> **Important**
>
> The embedded Dynamics 365 Contact Center workspace allows your representatives to send your organization's data between Dynamics 365 Contact Center and non-Microsoft customer relationship management (CRM) systems. Non-Microsoft CRM systems are Non-Microsoft Products and are subject to applicable third-party terms and data handling practices.

- [Install in Production or Developer Edition](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tak000000xbUzAAI)
- [Install in Sandbox](https://test.salesforce.com/packaging/installPackage.apexp?p0=04tak000000xbUzAAI)

Both links install **D365ContactCenter version `0.2.0.1`**, package version ID `04tak000000xbUzAAI`. Choose the link for your target Salesforce environment and sign in as an administrator.

This version was promoted from Beta to **Released on November 29, 2026** and is eligible for production installation, subject to org compatibility and permissions. It remains a second-generation unlocked package without a namespace, not a managed package. Validate installation, upgrades, and required workflows in a test org before production deployment.

> [!IMPORTANT]
>
> This software is licensed to you under your organization’s Microsoft Dynamics 365 subscription. You may only use the software with Dynamics 365 and subject to the terms of your Dynamics 365 subscription agreement. If you do not have an active subscription for Dynamics 365, you may not use the software. © Microsoft Corporation

## Release notes - 0.2.0.1

Built November 24, 2026; released November 29, 2026.

- **Contact click-to-call without Open CTI:** Adds an optional Contact button that opens the existing CCW dialer with a number. The representative explicitly places the call.
- **Contact screen-pop without Open CTI:** Adds an optional listener that resolves accessible Salesforce Contacts using screen-pop events and conversation context. Ambiguous or missing matches do not automatically navigate.
- **Optional account panels:** Adds an Account View that reads authorized Salesforce data. Account Cards and Next Best Action are static demo content, not AI recommendation services.
- **Desktop notifications:** Updates the container, iframe bridge, and embedded SDK for embedded desktop-notification support.
- Retains opt-in bounded Dataverse reads.

Optional components require administrator placement, applicable permissions, and workspace instance and Host API allowlist configuration. Installing this package does not deploy or update the separately hosted CCW application. Release promotion did not itself verify installation, upgrade compatibility, or live browser/voice flows.

## Get started

Follow the [installation instructions](INSTALL.md).

For integration APIs, see [CCaaS SDK APIs](../../documentation/CCaaS%20SDK%20APIs/README.md).
