---
title: "Block user"
stoplightId: "zie801wkbcfer"
---

# Manual Moderation: Block-user

When manually moderating content, there is now a new capability to Block a user and take various anti-fraud related activities at the same time. This feature can be found at the bottom of each item, in the manual queues at can be access through the corresponding button:

![Screenshot 2025-11-24 130944.png](/images/75c26ba950-screenshot-2025-11-24-130944.png)

The capability allows for:

![Screenshot 2025-11-24 131432.png](/images/9f79814888-screenshot-2025-11-24-131432.png)

As seen above, one can:
- Block and reject any **future** items from `userID=46485765`
- Reject any **pending** items (current, the present queue, or all other queues)
- Revoke all items from said user
- Push **future** ads in a separate queue (instead of simply **Blocking** them)

### Notes
Occasionally, some of the above options might be grayed out. This can happen for the following reasons:
- #1 and #4: Either the agent doesn't have the right privilages to create new Lists. For more detailes on privilages, please look [here](How-do-roles-and-permissions-work.md).
- #3: There are no past, approved items, that can be revoked.

## Block and auto-reject
Once the decision has been made to **Block & Auto-Reject** a user, the moderator is asked to either select the *List* that will be used to blacklist said user, or if a new *List* will be created:

![Screenshot 2025-11-24 132210.png](/images/0c03706f45-screenshot-2025-11-24-132210.png)

Additionally, a refusal reason must be supplied for future references.

## Reject Pending Items
In case, we decide to instead reject all pending items from said user, one needs to provide for a refusal reason for future references:

![Screenshot 2025-11-24 132702.png](/images/369ee00cc8-screenshot-2025-11-24-132702.png)

Currently there is a hard limit at the first **1k** items to be rejected.

## Revoke Approced items

As the name implies, past approved items from the offending user, will be refused. 

Currently there is a hard limit at the first **1k** items to be revoked.

## Send Future items to Manual Review
Finally, in case that the need is to simply offer a more detailed view at that user's activities instead of simply blocking all activity, one can simply divert all future content from said user to a dedicated *Queue*. Again, the agent is asked to select either an existing *Queue* or to create a new *Queue* for that purpose, and also whether to add the "offending" user in an existing *List* or to create a new one altogether. 

![Screenshot 2025-11-24 133205.png](/images/4eeb1ad492-screenshot-2025-11-24-133205.png)  
