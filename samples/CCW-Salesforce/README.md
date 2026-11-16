# Dynamics 365 Contact Center workspace in Salesforce

Use this project page to find installation guidance for the embedded Dynamics 365 Contact Center workspace (CCW) in Salesforce. To share the project page, open this README in GitHub and copy the page URL.

The Salesforce integration hosts the Microsoft-hosted workspace in a Salesforce Lightning app. This page is separate from the [Salesforce CTI driver extension sample](../../README.md#salesforce-extension); that sample is not the CCW Salesforce installation package.

## Sample package and download disclaimer

> [!NOTE]
> **Important**
>
> The embedded Dynamics 365 Contact Center workspace allows your representatives to send your organization's data between Dynamics 365 Contact Center and non-Microsoft customer relationship management (CRM) systems. Non-Microsoft CRM systems are Non-Microsoft Products and are subject to applicable third-party terms and data handling practices.

**Package availability:** This project page does not currently provide a verified sample package download or installation link. Obtain the approved package install URL, version, supported Salesforce environments, and workspace URL from your Microsoft representative before starting. Do not use a historical or unverified package URL.

This folder contains documentation, not an installable Salesforce package. The instructions below do not announce general availability or confirm that a production package has been released.

## Prerequisites

- A configured Dynamics 365 Contact Center environment and representative accounts with the required Contact Center access.
- A Salesforce Lightning organization supported by the package version you are installing.
- A Salesforce administrator with permission to install packages, assign access, edit the Lightning app, and configure trusted URLs.
- The approved package install URL and production or test workspace URL for your environment. Confirm both with your Microsoft representative.
- A supported browser and microphone access if you plan to use voice.

## Brief installation instructions

1. **Confirm the package.** Verify the publisher, package version, release status, and supported target environment with your Microsoft representative. Use a test environment to validate the integration before production rollout.
2. **Install in the intended Salesforce organization.** Open the approved package install URL, confirm that you are signed in to the correct organization, review the installation and data-access notices, and install the package for the intended users. Follow your organization's approval process for any third-party access prompts.
3. **Assign access.** Grant the intended representatives the package permissions required by that version and confirm that they can also access the Dynamics 365 Contact Center environment. Do not grant unrelated administrator permissions.
4. **Add the workspace component.** In Salesforce Setup, use **App Manager** to add `d365EdgeContainer` to your Lightning app's utility bar, or use **Lightning App Builder** to place it in a supported App, Home, or Record Page region. Give the panel or page region enough width and a defined height for the workspace, then save and activate the configuration for the intended users.
5. **Configure the component.** Set **D365 Org URL** to your Dynamics 365 organization and **Edge URL** to the approved regional workspace URL. Do not leave a test or preproduction URL configured for production. Review the layout and screen-pop settings for the chosen placement.
6. **Configure trusted URLs.** In Salesforce **CSP Trusted Sites** or **Trusted URLs**, allow the workspace origin to load in a frame. Configure the approved Microsoft sign-in origin as required for authentication and microphone access for voice, following the package's security guidance. Use only the required origins, not broad wildcard entries.
7. **Keep optional data access narrow.** If custom Salesforce components use the host API, enable only the events and requests required for that integration. Leave optional requests disabled unless your administrator has reviewed their data access and side effects.
8. **Verify as a representative.** Open the configured Lightning app and workspace component, sign in with the intended Microsoft account, and confirm that the correct Contact Center workspace loads. Verify the panel layout and the configured interaction flow. For voice, allow the browser microphone prompt and perform a test call. Validate again with a non-administrator account before rollout.

If installation fails or the component is missing, confirm the package version and permissions with your Microsoft representative. For a blank workspace or failed sign-in, check the configured organization/workspace URLs and Salesforce trusted URL settings before granting additional access.

## Related documentation

- [CCaaS SDK APIs](../../documentation/CCaaS%20SDK%20APIs/README.md)
- [SDK API reference](../../documentation/CCaaS%20SDK%20APIs/API-Reference.md)
