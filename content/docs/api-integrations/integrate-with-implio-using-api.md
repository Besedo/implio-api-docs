---
title: "Integrate with Implio using API"
stoplightId: "4etkbo2s24fq7"
---

## How to integrate with Implio using the API key

Setting up the integration between Implio and your service requires some level of technical expertise. This page contains all the information needed to start the integration process.

### API Documentation and Token

Full [API documentation](/api/) can be found here.

API settings can be found under the cogwheel icon on the top right menu -> API Integration![api_token1.png](/images/fe375de744-api-token1.png)

![api_token2.png](/images/d28536d02a-api-token2.png)

### API Key Renewal

For security purposes, administrators can trigger an **API key rotation** directly from the API Integration settings. When a renewal is triggered:

1. A new API key is generated alongside the existing one.
2. **Both keys remain valid for 48 hours**, giving you time to update your integration with the new key.
3. After 48 hours, the old key is deactivated.
4. An email notification is sent to **all administrators** of the team informing them of the key change.

> **Note:** A maximum of **2 concurrent API keys** can exist at any time. API key renewal can be triggered once every 24 hours. Only users with the **Admin** role can perform this action.

Additionally, API keys can now be managed programmatically via the **Team API Key API**. See the [API documentation](/api/) for details.

### Getting Started With the Integration

The integration with Implio consist of two parts:

- Publish your data into the Implio API
- Retrieving the moderation result

It’s recommended to send your data into Implio when:

- The content is first created
- Changes to the content was made

### Receiving Finished Items from Implio

Results are available in two ways: Callbacks to your servers or a batch fetch.  Analyse the result and apply the moderation decision to your content, e.g. remove the content, send an e-mail to the user, ...

#### Callback to your servers

Use this option if you have a web server available.

A callback URL can be configured in Settings -> API Integration when you are logged into Implio. This URL will be fired as soon as the item has finished in Implio and retried up to 10 times if no successful request (200 OK) to your servers. When using the callback URL it’s suggested to do these actions idempotent to avoid sending the same approve/refuse email to your users should the URL be triggered twice.

#### Batch fetch

Use this option if you do not have a web server. This option will use the search API to get the items based on timestamps.

For more information read the section in the [API Documentation](/api/)

