---
title: "Item revisions handling"
stoplightId: "gncj6aimpwitd"
---

# How are item revisions handled

Implio keeps track of all revisions of an item (i.e. all changes made to an item after its original version) and handles them efficiently.

### Revisions in manual moderation interface

Multiple revisions of the same item and awaiting moderation are grouped together in the manual moderation queue. This helps speed up the moderation process as the moderator only has to review the latest revision of an item and can disregard the older revisions.

This is how multiple revisions of an item are represented in the manual moderation interface:
![Item_revisions.png](/images/0e74bb2830-item-revisions.png)

### Revisions in API 
At the API level, you will get an outcome for each and every revision:

- **approved** or **refused** for the latest revision,
- **no decision** for any older revision that hasn't been moderated.