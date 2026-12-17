---
title: "Key concepts"
stoplightId: "erzzwanzaia3e"
---

## Key Concepts

This article contains a breakdown of key concepts in Implio.

### Items

A piece of content that enters Implio is called *an item.* Each item gets assigned an individual **taskID**, which will follow through the entire moderation process, all the way back to you.

After an item is submitted to Implio for moderation through the API, all automation rules enabled in your team are evaluated. This process can take a few seconds during which the item will have a Processing status.

After all rules have been evaluated, an item will end up with one of the following statuses: *Approved*, *Refused*, *Reviewable* or *No decision*.

### Items FAQ

Part | Description 
-----|-------------
 **Task ID** | The unique ID that Implio assigns each item. This will follow the item through the moderation process all the way back to you. 
 **Remote ID** | The unique ID that a piece of content has been assigned by the customer, before entering Implio.The item will keep it’s remote ID so that it can be tracked all the way through the moderation process.
 **Content** | This refers to the content of the item, for example the text or an image.
 **User** | This is the end-user who published the piece of content on your site.
 **Location** | The location from where the content was published.

Item Status | Description 
------------|------------
 **New** | The item has reached Implio but not yet been processed. 
 **Automation** | The item is going through the automation process. 
 **Manual Review** | The item is waiting for someone to manually review it. 
 **Finished** | The item is finished and a decision will be sent to your system.

Decision | Description 
---------|----------
 **Approved** | The item is approved for publishing. 
 **Refused** | The item is refused. A refused item contains a refusal reason. 

### Automation

Automation allows you to leverage the full power of Implio. You can automatically approve, refuse and send items to manual review, as well as highlight certain words and add notes to the manual review panel.

![Screenshot 2025-10-31 160855.png](/images/2cebf27573-automation-section.png)

#### *Rules*

Automation in Implio builds on rules. Implio tests incoming items against all active rules in order to find a match and make a decision. 

A Rule consists of an expression and an action.

![Screenshot 2025-10-31 161143.png](/images/3f340b385e-edit-rules.png)

#### *Expressions and Actions*

An Expression decides whether an item matches a rule or not. 

An Action is a suggested action that a particular rule gives to an item. Since an item can be matched to multiple rules, this might not always be the final decision. You can choose from four types of actions: Refuse, Approve, Manual or Nothing, where “nothing” is most often used for analytics purposes. Read more about decisions under orchestration.

[>>Read more about Orchestration](/docs/automation/how-does-automation-work/)

#### *Lists*

Lists can be used to facilitate rules that include multiple keywords. These keywords could either be exact or regular expressions. 

![Screenshot 2025-10-31 161340.png](/images/83074d5c6d-list.png)

[>>Read more about Lists](/docs/automation/how-to-guides/create-and-manage-lists/)

#### *Orchestration*

Based on the action/s of the rule/s that match an item, the orchestration function will make a final decision to Approve, Refuse or Require Manual Moderation. If an item matches multiple rules, the orchestration flow will decide the final decision.

[>>Read more about Orchestration](/docs/automation/how-does-automation-work/)

### Manual Moderation

Items that require manual review are sent to the manual moderation panel.

![Screenshot 2025-11-07 113658.png](/images/d87267ed98-queues.png)

#### *Default Inbox*

Items that are sent to manual moderation enters the default inbox for first line moderation. Items in this inbox can be manually either approved, refused or escalated. You can also choose select to send improvement suggestions to the end user.

![Screenshot 2025-11-07 113316.png](/images/858fc7dfee-default.png)

#### *Escalated Inbox*

Items that have been escalated from the default inbox enters the escalated inbox. These items could for example need extra work or an expert review.

![Screenshot 2025-11-07 113428.png](/images/155c1a66ef-escalated.png)


#### *Content Locking*

An item that enters the manual review panel gets locked to the first agent or moderator that loaded it for **10 minutes**. It will not be possible to open this item in another tab or for other agent to load it. This is to avoid that two moderators working on the same item at the same time.