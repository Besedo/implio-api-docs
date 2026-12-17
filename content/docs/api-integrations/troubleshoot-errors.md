---
title: "Troubleshoot errors"
stoplightId: "8plm2k67xqx0x"
---

## How to troubleshoot errors in requests

### Monitoring errors
You can send items to Implio using this API endpoint: https://api.implio.com/v1/ads. Items can be sent as batches or one by one. For every call you make, we reply with a confirmation that your items have passed our validation or not.

If there are multiple validation errors for a same item we will only return the first error spotted. This behaviour is there to optimize our response time. 

During the integration process with Implio, it is recommended to use the same endpoint with an additional parameter - https://api.implio/v1/ads?verboseErrors=1. Adding this parameter enables you to receive every validation errors that were encountered, even if on the same item.


Error no.| Validation
---------|----------
 200 | OK 
 400 | Bad Request
 401 | Wrong API key 
 404 | Wrong route 
 429 | Reached limit
 500 | Nothing to do here

### JSON payload size limit

API requests with JSON payloads that exceed the maximum allowed document size will be rejected with a **400 Bad Request** error. Ensure that your API requests stay within the size limit. If you are submitting items with very large content fields or many images, consider splitting them into smaller batches.

### Rate limiting and throttling

Implio applies rate limiting (HTTP **429** responses) to protect the service from excessive traffic. If you receive a 429 error, wait before retrying.

Throttling limits are configurable at the **organization** level via the organization service. Contact your account manager or the Besedo product team to adjust your rate limits if your integration requires higher throughput.