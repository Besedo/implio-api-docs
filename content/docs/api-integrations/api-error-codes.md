---
title: "API Error Codes"
stoplightId: "hfgsnwpspzjfn"
---

Error Codes

This page consolidates all error codes returned by the Implio API across the different HTTP methods.

### POST /v1/ads

| API Method | Error Code | Explanation |
|---|---|---|
| POST | 400 | Bad Request. Happen when invalid content is sent ( invalid json, bad HTTP headers... ) |
| POST | 401 | Unauthorized. Please check that your API key is valid, and set as a value of `X-Api-Key` HTTP header |
| POST | 413 | Request entity too large. |
| POST | 429 | You receive this error when you get throttled by the API. Please wait before sending other requests. If you have exceeded your quotas, please contact us. |
| POST | 500 | Internal Server Error. Please retry your request. |
| POST | 502 | Bad Gateway. Please retry your request. |

### GET /v1/ads

| API Method | Error Code | Explanation |
|---|---|---|
| GET | 429 | You receive this error when you get throttled by the API. Please wait before sending other requests. If you have exceeded your quotas, please contact us. |

### DELETE /v1/ads

| API Method | Error Code | Explanation |
|---|---|---|
| DELETE | 400 | Bad Request status code is returned in any of the following cases: mutually-exclusive parameters were supplied, e.g. userId and taskId; a parameter was incorrectly formatted, e.g. fromDate or toDate is not in ISO 8601 format; time interval between fromDate and toDate is more than 1 day. |
| DELETE | 401 | Unauthorized |
| DELETE | 500 | Internal Server Error |