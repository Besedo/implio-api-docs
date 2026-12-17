---
title: "What is an item"
stoplightId: "6rrcfhqwp745t"
---

## What is an Item?

### Overview

Any piece of content that enters Implio is called an **item** (*aka document*). Items can be marketplace ads, user profiles, messages, chats, single images or videos, etc. The platform is elastic and generic enough to work with a multitude of items.

|  |  |
|---|---|
| ![marketplace-ad-item-hero.png](/images/94fcb9ced8-marketplace-ad-item-hero.png) | ![user-profile-item-hero.png](/images/95790b98c0-user-profile-item-hero.png) |
| ![message-item-hero.png](/images/b85bfd30bd-message-item-hero.png) |  |

Items are submitted to Implio in batches (*i.e. of minimum one item*) via the API. Each item gets assigned an individual task ID, which will follow it through the entire process, all the way back to you.

![Screenshot 2025-11-07 115600.png](/images/1d9c09ceaa-screenshot-2025-11-07-115600.png)

### Components of an item

Part | Description
-----|------------
 Task ID | The unique ID that **Implio** assigns automatically to each item. This will follow the item through the moderation process all the way back to you.
 ID or Item ID or Remote ID| The unique ID that is assigned by **your system** to a piece of content, before submitted to Implio. Implio will display it in its interface and also provide it with every decision that you receive from our API so that you can track items both in Implio and in your system. 
 Content | This refers to the content of the item itself, for example the text, message or image. 
 User | This is the end-user who published the piece of content on your site. 
 Location | The location from where the content was published. 
 Customer specific fields | Any attribute which you want to send to Implio and that doesn't fit in the default list of fields accepted by our API. These specific attributes can still be used for automation and are displayed in manual moderation  
 Metadata | All the additional information that is saved as your item goes through the moderation process. It contain information such as the moderation decision, the moderator who took the decision, the name of an automation rule that matched, ...

### Possible decisions

When a item has gone through the automation part of Implio it will return to you with one of the following decisions: **Approved**, **Refused** or **No decision**.

Decision | Description
---------|------------
 Approved | The item is approved and complies with **your** moderation policies
 Refused | The item is refused. A refused item contains also a **pre-configured** refusal reason.
 No decision |  Implio couldn't take a moderation decision for the item. This is eithr used for instance when multiple versions of the same item have been submitted, or when the signals are not strong enough to accept or reject an item. Additinally, Implio may send you the decision for the latest version and "no decision" for all the outdated versions which weren't moderated.

### Updated items

When an item is edited in your system by an administrator or the end user, you need to re-submit the item to be moderatd again. Implio will group multiple edits of a same item together in the manual moderation interface via unique **Item ID** that you provide.