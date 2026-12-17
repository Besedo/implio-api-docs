---
title: "Velocity signals"
stoplightId: "llc37tywe9u7n"
---

# Velocity-signals

![velocity-filters-hero.png](/images/c5d571b349-velocity-filters-hero.png)

## Introduction

Velocity signals are signals based on how fast and how often something happens in a given time window (*aka behavioural patterns*). They're used mainly for spam, scam, and abuse detection — spotting a burst of activity that looks more like automated or fraudulent behavior than normal usage.

Velocity is exposed two ways: as **item-count counters** per rolling time window, and as **approval/refusal streaks** computed by the velocity service. Both are available as BLANG variables, so rules can trigger when activity crosses a threshold you define. Time windows and thresholds can be configured per customer.

Velocity signals needs to be enabled for your organization — if you're not sure whether it's active for your team, check with your **Besedo representative**.

## User item-count velocity variables

Implio tracks how many items a user sends in rolling windows:

| **Variable** | **Description** | **Type** | **Example** |
|---|---|---|---|
| $user.itemCount.1minute | Number of items seen for that user over the past minute (past 60 seconds). | Integer | 0 |
| $user.itemCount.1hour | Number of items seen for that user over the past hour (past 60 minutes). | Integer | 1 |
| $user.itemCount.1day | Number of items seen for that user over the past day (past 24 hours). | Integer | 4 |
| $user.itemCount.1week | Number of items seen for that user over the past 7 days. | Integer | 10 |
| $user.itemCount.1month | Number of items seen for that user over the past 30 days. | Integer | 34 |
| $user.itemCount.1year | Number of items seen for that user over the past 12 months. | Integer | 60 |

### Examples

- `$user.itemCount.1minute > 5` — matches a user sending more than 5 items within a single minute
- `$user.itemCount.1day > 50` — matches a user whose posting volume for the day looks abnormally high

## Approval/refusal streak velocity variables

Separately, the velocity service tracks consecutive approval and refusal streaks for a user:

| **Variable** | **Description** | **Type** | **Example** |
|---|---|---|---|
| $approvedInARow | Number of consecutive items from the same user that have been approved. Resets to 0 when an item is refused. | Integer | 12 |
| $refusedInARow | Number of consecutive items from the same user that have been refused. Resets to 0 when an item is approved. | Integer | 3 |

> **Note:** These differ from `$user.approvedStreak` and `$user.refusedStreak` (documented in [How to write automation rules using BLANG](How-to-write-automation-rules-using-BLANG.md)). `$approvedInARow` and `$refusedInARow` are computed within the velocity service specifically for velocity-based automation rules.

### Examples

- `$refusedInARow >= 3` — matches when a user has had 3 or more items refused in a row
- `$approvedInARow >= 10 AND $price < 1000` — auto-approve low-value items from a user with a strong recent approval streak

## Velocity filters in rules

Velocity filters are typically used to say things like:

- If a user sends too many items or messages within 1 minute / 1 hour / 1 day, flag, refuse, or take no action.
- Combine velocity with other signals — for example, the same user posting multiple times within 1 minute or 1 day — to detect fraud or scam waves.
- Time windows and thresholds can be configured per customer (1 minute, 1 hour, 1 day, 1 week, and so on).

## Use cases

- Detecting spam waves
- Detecting scam listings (cars, risky categories, gold bars, and similar) by combining velocity with approval percentages and number of items per user
- Detecting messaging fraud by combining velocity with other metrics
- Refusing repeated posts from the same user in a short time

## Related articles

- [How to write automation rules using BLANG](How-to-write-automation-rules-using-BLANG.md)
- [BLANG data types](BLANG-data-types.md)
- [BLANG operators](BLANG-operators.md)

