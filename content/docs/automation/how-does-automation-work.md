---
title: "How does automation work"
stoplightId: "p1roazipb9nc5"
---

## How does automation work

### Overview

Implio features a flexible rule engine, which controls all aspects of automation. 

Rules are expressed in a simple language named Blang. It allows several conditions to be combined together using boolean logic and comparison operators. 

These conditions can operate on the following: 

- Any content, user, location or customer-specific field sent through our API 
- The output of a regular expression evaluated on a text field 
- The result of any text or image AI model (e.g. language detected, number of profanity terms, presence of    contact information…) or geolocation fields
- The result of a custom machine learning model
- Velocity variables (e.g. number of consecutive approvals or refusals for a user)
- Reverse image search results (e.g. number of matches found on the internet)
- User-agent information (e.g. client type, version)

### Rule actions

Automation rules have an associated action that is triggered when the rule's conditions are satisfied for an incoming item.

Here is a description of all supported actions:

- *Approve*: instructs Implio to approve the item
- *Refuse*: instructs Implio to refuse the item, with a specific refusal reason
- *Send to manual queue*: instructs Implio to send the item to a specific queue for manual review.
- *No action*: instructs Implio to not perform any action, but still log the fact that the item matched the rule. This is useful for fine-tuning your rule, or simply to get a better understanding of incoming content.

Rules with an *Approve* or *Refuse* action can also include [user feedback](How-do-I-configure-user-feedback.md) values that are automatically attached to the moderation decision.

![Screenshot 2025-11-03 091449.png](/images/44bb56e857-screenshot-2025-11-03-091449.png)

But what happens when several *automation rules* have matched an item, each with a different action (*Approve, Refuse, Send to manual queue*)? This is where the **orchestration** comes into play. 

The orchestration turns a set of rule actions into a single moderation decision. It governs the priority of one action over another, and determines what happens when no *automation rule* with an actual action has matched.

> **Note:** Orchestration profiles are managed via the organization service. Changes to orchestration configuration are applied at the organization level.

### Default orchestration

This section describes the default orchestration for any new Implio team. We have found this orchestration to be the best-suited for most use cases.

The following diagram illustrates the priority between the different possible actions:

![Automation4.png](/images/c626700179-automation4.png)

1. *Approve* actions has the highest priority. This allows you to have whitelisting rules that will *Approve* content no matter what.

2. *Refuse* actions come next. Any *Refuse* rule will have priority over *Send to manual ones*.

3. In the absence of an *Approve* or a *Manual* action, any rule matched with a *Send to manual* queue action will trigger a manual review.

4. *Approve* being the **default action**, an item will be approved if no rule with a *Refuse* or *Send to manual* queue has matched.

### Velocity-based rules

Blang supports velocity variables that allow you to write rules based on the submission behavior of a user over time. This is useful for identifying repeat offenders or building trust with well-behaved users.

The following velocity variables are available:

| **Variable** | **Description** |
|---|---|
| $approvedInARow | The number of consecutive items from the same user that have been approved. Resets to 0 when an item is refused. |
| $refusedInARow | The number of consecutive items from the same user that have been refused. Resets to 0 when an item is approved. |

#### Examples

- $refusedInARow >= 3 — automatically refuse items from users who have had 3 or more consecutive refusals
- $approvedInARow >= 20 AND $price < 1000 — auto-approve low-value items from trusted users with a long approval streak

For the full list of available variables and operators, see [BLAG operators](BLANG-operators.md).

### Rule editor features

The rule editor in Implio includes the following features to help you write and manage rules:

- **Autocomplete**: The rule editor provides autocomplete suggestions for Blang variables as you type, making it easier to discover and use available variables.
- **Search**: You can search and filter rules by their Blang expression content, making it easy to find rules that reference specific variables or values.
- **Comments**: You can add comments to your Blang expressions to document the intent of a rule. Rules containing comments will open in Advanced mode in the editor.