# Install CCW in Salesforce

Install **D365ContactCenter version `0.2.0.1`** in a compatible Salesforce organization, then connect it to your Dynamics 365 Contact Center workspace. This unlocked package was promoted to Released on November 29, 2026 and is eligible for production installation. Validate installation, upgrades, and required workflows in a Developer Edition or Sandbox org before production deployment.

## Package links

Review the [Important data-handling disclaimer](README.md#released-package) and [release notes](README.md#release-notes---0201) before installing.

- [Install in Production or Developer Edition](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tak000000xbUzAAI)
- [Install in Sandbox](https://test.salesforce.com/packaging/installPackage.apexp?p0=04tak000000xbUzAAI)

Both links install package version ID `04tak000000xbUzAAI`; use the link that matches your target environment. Upgrade compatibility from earlier Betas has not been verified; test the intended path before changing an existing installation.

## Before you begin

- Have Salesforce administrator access to the intended Production, Developer Edition, or Sandbox organization.
- Have a configured Dynamics 365 Contact Center environment and representative accounts with the required access.
- Obtain your Dynamics 365 organization URL and regional workspace URL from your Microsoft representative.

## Install and configure

1. Open the matching package link above. Sign in to the intended Salesforce organization, verify version `0.2.0.1` and the package version ID, review the publisher and installation notices, and install the package. For initial testing, select **Install for Admins Only**.
2. Grant the intended representatives the required package permissions and Dynamics 365 Contact Center access.
3. Add `d365EdgeContainer` to your Lightning app's utility bar through **Setup > App Manager**, or place it on a Lightning page through **Lightning App Builder**. Set a suitable panel width and a defined height.
4. Set the component's **D365 Org URL** and **Edge URL** to your environment's URLs. Save and activate the app or page for the intended users.
5. In **CSP Trusted Sites** or **Trusted URLs**, allow the required workspace and Microsoft sign-in origins according to your security policy. Allow framing for the workspace and microphone access for voice. Keep optional host API requests disabled unless reviewed and required.
6. Open the app as a representative, sign in to Microsoft, and confirm that the workspace loads. For voice, allow the browser microphone prompt and make a test call.

If the workspace is blank or sign-in fails, check the configured URLs, trusted sites, and user permissions.

[Back to the project page](README.md)
