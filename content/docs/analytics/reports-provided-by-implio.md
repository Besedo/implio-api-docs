---
title: "Reports provided by Implio"
stoplightId: "903rjqc8t37bp"
---

## What reports can Implio provide

### Workforce Planning

Items incoming in Implio per hour and per category


Column A | Column B
---------|----------
 ad_category| Category
 all_received | Number of received items
 total_processed  | Total processed items
 refused_automation  | Refused via automation
 approved_automation | Approved via automation
 no_decision | Items returning no decision
 approved_manual | Manually approved items
 refused_manual | Manually refused items
 average (s) | Average time in seconds for decision

### Volume per hour

Incoming volumes of items in Implio across all categories

Column A | Column B
---------|---------
 Number of ads | Number of items sent in Implio for the hour
 Number of ads (percent of total) | Percentage of all items for the day
 Approved | Number of items approved for the hour
 Approved (percent of number of ads) | Percentage of items approved for the hour
 Approved (percent of total number of ads) | Percentage of items approved for the day
 Deferred | Number of items deferred/escalated for the hour
 Deferred (percent of number of ads) | Percentage of items deferred/escalated for the hour
 Deferred (percent of total number of ads) | Percentage of items deferred/escalated for the day
 No decision | Number of items with no decision for the hour
 No decision (percent of number of ads) | Percentage of items with no decision for the hour
 No decision (percent of total number of ads) | Percentage of items with no decision for the day
 Refused | Number of items refused for the hour | 
 Refused (percent of number of ads) | Percentage of items refused for the hour
 Refused (percent of total number of ads) | Percentage of items refused for the day

### Filter Matches

Matches and moderation decision for every automation rule

Column A | Column B
---------|---------
 Filter ID | ID of rule
 Filter name | Name of rule
 Filter result | The action taken by the rule
 Total (percentage) | Total matches for this rule out of total items
 Total matches | Number of items matched by rule
 No decision | Number of times the decision of items have been no decision
 Approved | Number of times the decision of items have been approved


### Agent volume per hour

Moderation decision taken per agent per hour

Column A | Column B
---------|---------
 From date | Start date
 To date | End date
 Number of ads | Total number of items across all agents
 AGENT_EMAIL (total) | Total number of items handled by agent with email AGENT_EMAIL
 AGENT_EMAIL (approved) | Total number of items approved by agent with email AGENT_EMAIL
 AGENT_EMAIL (deferred) | Total number of items escalated by agent with email AGENT_EMAIL
 AGENT_EMAIL (refused) | Total number of items refused by agent with email AGENT_EMAIL

### Random Ads

Random list of items that were moderated for the purpose of verifying the moderation accuracy on a selected sample

Column A | Column B
---------|---------
 _id | Implio ID of the item
 remoteId.domain | Unique identifier for the team
 remoteId.id | Clients ID of the item
 sentinelUrl | Link to the item in implio
 current.meta.status | The decision on the item
 current.meta.timeEntered | When the item was sent into implio
 current.user.id | User ID
 current.user.name | Name of user
 current.user.emailAddresses | Email of user
 current.content.title | Title of content
 current.content.body | Text of content
 current.content.url | Url of content
 current.content.price | Price
 current.content.priceCurrency | Currency for Price
 current.content.category.name | Name of category
 current.content.images | Images
 current.content.address.city | City of of the item
 current.content.address.postcode | Postcode for the item
 current.content.address.countryCode | Country code for the item
 current.processingResults.name | Rules that matched

#### Settings that can be customised for this particular report:

- Number of items per moderation decision
- Moderation decisions to include (Refused, Approved)
- Timeframe for the items


