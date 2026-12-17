---
title: "Timestamps"
stoplightId: "3cy36cmacaqny"
---

## Timestamps

Multiple timestamps can be provided with each item pushed through the API in the JSON's content section. Three different timestamps provide information about when an user created or updated the content and when it was published (if applicable).


Type of timestamp | Description
------------------|----------
 createdAt | Date when the item was created in your system 
 updatedAt | Date when the item was last updated by the user or an admin in your system.
 publishedAt | Date when the item was public on your site or app

***It is also used in Implio to block potential duplicate requests. If you attempt to push multiple time the same item with the exact same id, content and the exact same updatedAt timestamp, only one item will be accepted in Implio and the rest will be blocked at API level.*

