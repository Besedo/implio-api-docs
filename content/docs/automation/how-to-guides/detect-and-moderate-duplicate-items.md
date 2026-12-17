---
title: "Detect and moderate duplicate items"
stoplightId: "ffle5wxfl0ay8"
---

## How to detect and moderate duplicate items

Thanks to its built-in duplicate detection filter, Implio helps you spot and clean out duplicates, either automatically, or after manually reviewing them.

What Implio considers a duplicate is when two separate items (i.e. with different id in your system) have the exact same title and body.

### Duplicate detection in automation rules

For each incoming item, the built-in duplicate detection filter counts the number of duplicate items found in your Implio team and sets the `$numberOfDuplicates` BLANG variable accordingly.

You can then filter duplicate items by setting up a rule with a condition on `$numberOfDuplicates`. For instance:

![Automation5.png](/images/d23c78bc9c-automation5.png)

By selecting the rule's action, you can choose between sending duplicate items to manual moderation or refusing them.

### Near-duplicate image detection

Near-duplicate image detection results are available in the moderation interface, helping moderators identify items that reuse images from previously submitted content.

You can also use **image lists** containing known phash values in your automation rules with the `SIMILAR` operator to automatically flag or refuse items containing known images:

`$images.fingerprint SIMILAR @blacklistedImages`

### Duplicate detection in moderation interface

From the manual moderation panel, you can see duplicates for the item being moderated:

![duplicates.gif](/images/77ed8337f0-duplicates.gif)


You can choose to approve or refuse the item after reviewing duplicates.