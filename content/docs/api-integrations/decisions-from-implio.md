---
title: "Decisions from Implio"
stoplightId: "01fgj52czz097"
---

## How to receive decisions from Implio

### Web hook

The best way to to receive decisions from Implio is by using its web hook. You can implement an API endpoint on your side that we will use to post item decisions back to you as soon as they have been taken. You can configure the web hook by going in *Cogwheel top right corner > API Integration* ![api_token1.png](/images/fe375de744-api-token1.png)  and inserting the web hook URL that you want to use. Please use an **HTTPS** endpoint to avoid security issues.

![api_token2.png](/images/d28536d02a-api-token2.png)

Every time we push new decisions back to you we will review the response code received from your API, should it send back any code different from 2xx we will consider it as a failure.

To verify the authenticity of incoming webhook requests, you can use the **X-Webhook-Token** header included in each request. For more details on authenticating requests, see [How to recognize requests from Implio](How-to-recognize-requests-from-Implio.md).

### Retry mechanism

In case of failure to push an item decision back to you we will retry to send it again up to 5 times with a waiting timeout between each retry attempt. The amount of time between the first and second attempt is of 5 minutes.

Read more about the web-hook in the [API documentation](/api/)

### Manual pull

An alternative method for getting moderation decisions from Implio is to pull them manually via API. You can use the GET /ads resource and provide a timestamp in milliseconds, we will then return to you the moderation results for the items moderated after the provided timestamp.

Using this way of getting results means that in your system you need ensure that you regularly try to pull from our API and that you keep track of the timestamps.

Note that you can only provide a timestamp which isn't more than 500 hours back in the past and that we always return batches of 1000 items at a time.

Read more about our [API resources](/api/#get-ads)

## What-are-the-decisions-Implio-provide

There are 3 final decisions provided by Implio :

- [ ] Approved
- [ ] Refused
- [ ] No decision

![Final decisions.png](/images/08ca4a27c9-final-decisions.png)

