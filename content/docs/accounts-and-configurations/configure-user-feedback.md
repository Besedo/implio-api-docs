---
title: "Configure user feedback"
stoplightId: "a02s1xv19wkaj"
---

## How do I configure user feedback

### Introduction

Feedback from the moderation team to the end-users can often be a great help to increase transparency of the reviewing policies on a website or an app as it helps educate your user and thus makes it easier for them to post their future content.

### Selecting a feedback

You can provide a feedback to your users in Implio any time you decide to moderate an item. A dropdown list containing the feedback appears both when reviewing in the manual moderation queue or when opening a specific item individually.

Pick one or multiple items from the list to give feedback to your end-users, don't forget to always provide.

> **Note:** If no feedback value is explicitly selected when moderating an item, all available feedback values will be selected by default. Make sure to explicitly choose the appropriate feedback(s) for each moderation decision.

![Manual_moderation_feedback.gif](/images/12a0b45c58-manual-moderation-feedback.gif)

### Configuring feedback values

Feedback values can be customised to your needs by our product team. You can directly provide us with the actual values as well as the respecting ids that you want to use. Providing us your internal ids will enable you to facilitate the API integration with Implio as it will prevent you from doing any sort of mapping.

Note that the feature doesn't necessarily need to be about providing feedback to the end-users but can also be used for other purposes on your side internally.

### Feedback in automation rules

Feedback can also be attached to moderation decisions automatically through automation rules. When configuring a rule with an *Approve* or *Refuse* action, you can specify which feedback value(s) should be included with the decision.

This is useful for providing consistent, automated feedback to end users without requiring manual selection by moderators. For example, a rule that refuses items containing prohibited content can automatically attach a "Prohibited content" feedback.

When multiple rules match an item and each specifies different feedback values, the feedback values are combined — the final decision will include all feedback values from all matched rules.

For more information on automation rules, see [How does automation work](How-does-automation-work.md).