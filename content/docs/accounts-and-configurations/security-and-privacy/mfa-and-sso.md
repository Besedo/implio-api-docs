---
title: "MFA and SSO"
stoplightId: "vhlodgrzydbn6"
---

# MFA and SSO

Implio supports both MFA and SSO for a more secure access to the platform and the client's data. MFA is enabled by the individual from within Implio whereas SSO requires integration between the SSO solution provider in Implio and your organization's supplier.

## MFA

To enable MFA one needs to go to the `User Settings` section and click on the link:

![Screenshot 2025-12-10 101957.png](/images/7c2a49a939-screenshot-2025-12-10-101957.png)

This brings the user to the next step, where one needs to scan a QR code with their prefered authentication app (Google Authenticator, Microsoft Authenticator, etc.):

![Screenshot 2025-12-10 102749.png](/images/e83af4ed6d-screenshot-2025-12-10-102749.png)

and then type the one-time code that the app has produced.

## SSO

SSO, or Single Sign-On, is a authentication scheme that allows users to sign-in once to an identity provider, and use that session across multiple services. For end users, this means simpler day-to-day operations with a single set of credentials to remember.

For operations/security teams, this means easier onboarding and offboarding: no need for their employees to create an account for Implio, their company IdP owns the identity information and can forward that to Implio. This also means that the ops/sec teams are completely in control of who can or cannot access external services, no more rogue accounts to chase in each third party tool the company is using: disable the account once, it is now blocked everywhere.

Currently, we use Auth0 as the identity provider. We only provide authentication and NOT authorization. Clients will need to set permissions inside the Implio app to each individual user.

In order to enable SSO, we need to know your identity provider (Google, Microsoft, Okta, Auth0, etc.) the protocol to be used (OAuth, SAML, etc.). For more detailes, please talk to your customer support representative.