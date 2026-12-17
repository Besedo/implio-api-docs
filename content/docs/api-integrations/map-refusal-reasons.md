---
title: "Map refusal reasons"
stoplightId: "mn2dbmy7ztvpk"
---

## Refusal reasons: default and customer specific

## Default refusal reasons
Every time Implio refuses an item, the result contains the id of the refusal reason, both in numerical and text form.

You can map these internally onto your own refusal reasons and/or use them to trigger a specific action like sending an email to the end user.

Implio uses a default set of refusal reasons for every new team:

ID | Refusal reason
---|---------------
272 | Offensive
273 | Animals
274 | Consumer goods
275 | Scam
276 | Illegal
277 | Images
278 | Arms
279 | Duplicate
280 | Other

## Customer specific refusal reasons
Refusal reasons can be customized for each Implio team. For example, customer specific refusal reasons can be:
- Fraud
- Forbidden
- Professional_use
- Banned images
- ...

Even for customer specific refusal reasons, you might still need to map them to your back-end reasons. 

There is no limit to the number of refusal reasons you can use. You can group them under different topics, allowing you to easily find them in the manual moderation interface: 

![Admin 9.png](/images/2c4e994aa9-admin-9.png)