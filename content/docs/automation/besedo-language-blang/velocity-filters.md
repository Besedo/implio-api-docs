---
title: "Velocity filters"
stoplightId: "kjo6or6n5x5bi"
---

## Velocity filters
Velocity filters are filters based on how fast and how often something happens in a given time window, used mainly for spam/scam and abuse detection. These are exposed as BLANG variables and as ML features, so rules and models can trigger when activity crosses thresholds. 

Examples of velocity filters are:
### User velocity counters
We track how many items a user sends in rolling windows, e.g.   
- $user.itemCount.1minute – items in last 1 minute
- $user.itemCount.1hour – items in last 1 hour
- $user.itemCount.1day – items in last 24 hours
- $user.itemCount.1week, .1month, .1year
        
### Velocity filters in rules
Velocity filters are used in rules such that to say things like:   
- If a user sends too many items/messages in 1 minute / 1 hour / 1 day → flag/refuse/no‑action.
- Combine velocity with other signals (e.g. velocity filter, and/or “same user posting multiple times within 1 minute / 1 day”) to detect fraud or scam waves.
- These can be configured per customer and per time window (e.g. 1 min, 1 hour, 1 day, 1 week).  
    
### Use cases mentioned:
- Detecting spam waves
- Detecting scam listings (cars, risky categories, gold bars, trumpet, etc.) by combining velocity with approval percentages and number of items per user
- Detecting messaging fraud by combining various other metrics
- Refusing repeated posts from the same user in a short time