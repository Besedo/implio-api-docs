---
title: "Automation rules"
stoplightId: "x92dd17ysz7lq"
---

##  How to write automation rules using BLANG

BLANG (or Blang) at Besedo is:

    A query language used to express filters and conditions on documents in Implio.

Rule (*aka* filters) are expressions over data types, parameters and operators and they represent processing of a piece of content.

### BLANG variables

BLANG variables can be groupped according to:
- Core text & language
- Text moderation & NLP counts

#### Variables representing API input[](url)

The following variables correspond to fields specific in the API request payload.

| **Variable** | **Description** | **Type** | **Example** |
|-------------|-----------------|-----------|--------------|
| $title | Title of an item | String | "For sale" |
| $body | Body of an item | String | "It is really nice" |
| $text | Concatenation of the title and body of an item, with a line break separating them. | String | "For sale<br>It is really nice" |
| $email | First email address of the user posting the item | String | "test@besedo.com" |
| $phoneNumber | First phone number of the user posting the item | String | "08-123 123 33" |
| $categoryName | Category name of the item | String | "Cars" |
| $categoryId | Category ID of the item | String | "cars", "vehicles-cars" or "22" |
| $price | Price of the item | Number | 1400 |
| $currency | **ISO 4217** currency code | String | "EUR" |
| $type | Type of the item | String | "buy", "sell" or "rent" |
| $userId | Id of the user posting the item | String | "fjuki97" |
| $userName | Username of the user posting the item | String | "Fjodor Kiriakos" |
| $city | City name | String | "Stockholm" |
| $postalCode | Postal (zip) code | String | "12346" |
| $region | Region | String | "Stockholm" |
| $countryCode | Two-letter country code (**ISO 3166-1 alpha-2**) | String | "SE" |
| $ip | IP address of the user posting the ad | String | "127.0.0.1" |
| $status | Status of the item in your system | String | "published" |
| $images.count | Number of images that the item contains | Integer | 3 |
| $images.failCount | Number of item images that failed to be retrieved from the specified URL and therefore couldn't be processed | Integer | 0 |
| $videos.count| Number of videos that the item contains | Integer | 1 |
| $images.fingerprint | Image fingerprint (phash) calculated by implio to identify and compare images between each other. | String | "c6766953849aae6ba53cdd87e1b6342c6" |

### Variables representing user's moderation history

The following variables contain statistics about the moderation history of the user (referred to by the user.id specified in the API request payload) to date.

| **Variable** | **Description** | **Type** | **Example** |
|---------------|-----------------|-----------|--------------|
| $user.itemCount | Number of items seen in Implio for that user to date. | Integer | 10 |
| $user.itemCount.1minute | Number of items seen in Implio for that user over the past minute (past 60 seconds). | Integer | 0 |
| $user.itemCount.1hour | Number of items seen in Implio for that user over the past hour (past 60 minutes). | Integer | 1 |
| $user.itemCount.1day | Number of items seen in Implio for that user over the past day (past 24 hours). | Integer | 4 |
| $user.itemCount.1week | Number of items seen in Implio for that user over the past day (past 7 days). | Integer | 10 |
| $user.itemCount.1month | Number of items seen in Implio for that user over the past month (past 30 days). | Integer | 34 |
| $user.itemCount.1year | Number of items seen in Implio for that user over the past month (past 12 months). | Integer | 60 |
| $user.decisionCount | Number of items with an Approved or Refused decision for that user to date. | Integer | 10 |
| $user.noDecisionCount | Number of items without a decision (No decision) for that user to date. | Integer | 0 |
| $user.approvedCount / $user.refusedCount | Number of Approved (resp. Refused) decisions for that user to date. | Integer | 9 / 1 |
| $user.approvedPercentage / $user.refusedPercentage | Percentage of Approved (resp. Refused) items over decision count for that user to date. | Integer | 90 / 10 |
|$user.approvedStreak  $user.refusedStreak | Number of items last Approved (resp. Refused) in a row for that user to date. <br> <br> If the last decision is not Approved (resp. Refused), then $user.approvedStreak (resp. $user.refusedStreak) will necessarily have a null (0) value. | <br> <br>Integer |<br> <br> 5  <br>0 |

### Velocity variables

The following velocity variables track consecutive approval and refusal streaks and are computed automatically by the system:

| **Variable** | **Description** | **Type** | **Example** |
|---|---|---|---|
| $approvedInARow | The number of consecutive items from the same user that have been approved. Resets to 0 when an item is refused. | Integer | 12 |
| $refusedInARow | The number of consecutive items from the same user that have been refused. Resets to 0 when an item is approved. | Integer | 3 |

> **Note:** These variables differ from `$user.approvedStreak` and `$user.refusedStreak` above. The velocity variables (`$approvedInARow`, `$refusedInARow`) are computed within the velocity service and are designed for use in velocity-based automation rules.

#### Examples

- $refusedInARow >= 3 — matches when a user has had 3 or more items refused in a row
- $approvedInARow >= 10 AND $price < 1000 — auto-approve low-value items from trusted users

### Variables augmented from input

#### Geolocation

The following variables allow you to leverage the built-in automatic geolocation of end users in your automation rules.

See [How to locate end users using geolocation](How-to-locate-end-users-using-geolocation.md) to learn more about geolocation and how to make use of it.


| **Variable**    | **Description**                                                                                              | **Type** | **Example** |
| --------------- | ------------------------------------------------------------------------------------------------------------ | -------- | ----------- |
| $geoCity        | Name of the city *(**in English**)* associated with the user's geolocation at the time of posting                | String   | "Stockholm" |
| $geoContinent   | Name of the continent *(**in English**)* associated with the user's geolocation at the time of posting           | String   | "Europe"    |
| $geoCountry     | Name of the country *(**in English**)* associated with the user's geolocation at the time of posting             | String   | "Sweden"    |
| $geoCountryCode | Two-letter country code *(**ISO 3166-1 alpha-2**)* associated with the user's geolocation at the time of posting | String   | "SE"        |
| $geoPostalCode  | Postal code associated with the user's geolocation at the time of posting                                    | String   | "117 43"    |


#### User agent

The following variables allow you to leverage information extracted from the user.agent field supplied in the API.


| **Variable**             | **Description**              | **Type** | **Example** |
| ------------------------ | ---------------------------- | -------- | ----------- |
| $user.agent.device.type  | Type of device               | String   | "mobile"    |
| $user.agent.device.model | Device model                 | String   | "Pixel 6"   |
| $user.agent.device.brand | Device brand                 | String   | "Google"    |
| $user.agent.client.name  | Client (browser or app) name | String   | "Chrome"    |
| $user.agent.os.family    | Operating system family      | String   | "Android"   |
| $user.agent.os.version   | Operating system version     | String   | "13"        |
| $user.agent.cpu.architecture   | CPU architecture    | String   | "amd64"        |

Additionally, the following shorthand user-agent variables are available:

| **Variable**       | **Description**                                                      | **Type** | **Example**    |
|--------------------|----------------------------------------------------------------------|----------|----------------|
| $user.agent        | The full raw user-agent string                                       | String   | "Mozilla/5.0 …" |
| $client.version    | The parsed version of the client application                         | String   | "15.2.1"       |
| $client.major      | The major version number of the client application                   | String   | "15"           |
| $client.type       | The type of client                                                   | String   | "browser"      |

#### Reverse image search

The following variables are available when reverse image search is enabled for your organization. They expose the results from the TinEye reverse image search API.

See [How does reverse image search work](Automation/Reverse-image-search.md) for more details.

| **Variable** | **Description** | **Type** | **Example** |
|---|---|---|---|
| $images.reverseSearch.totalMatches | Total number of reverse image search matches found across all images in the item. | Integer | 5 |
| $images.reverseSearch.totalBacklinks | Total number of backlinks (URLs where matching images were found) across all images. | Integer | 12 |
| $images[n].reverseSearch.matches | Number of reverse image search matches found for the image at index `n`. | Integer | 3 |
| $images[n].reverseSearch.backlinks | Number of backlinks found for the image at index `n`. | Integer | 7 |

#### Text detection (OCR) area and count

The following variables expose the results of text detection on images. They complement the OCR variables documented in the [Image Vision features](Image-Vision-(AI)-models-and-features.md) article:

| **Variable** | **Description** | **Type** | **Example** |
|---|---|---|---|
| $images.text.area | Total area (as a proportion of the image) covered by detected text, aggregated across all images. | Number | 0.35 |
| $images.text.count | Total number of text regions detected across all images. | Integer | 4 |
| $images[n].text.area | Area covered by detected text in image at index `n`. | Number | 0.2 |
| $images[n].text.count | Number of text regions detected in image at index `n`. | Integer | 2 |

#### Deduplication

The following variables allow you to leverage the built-in duplicate detection capabilities of Implio in your automation rules.

See [How to detect and moderate duplicate items](How-to-detect-and-moderate-duplicate-items.md) to learn more about duplicate detection and how to make use of it.


| **Variable**                | **Description**                                                                                                                                                                                                                                                                                              | **Type** | **Example** |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ----------- |
| $numberOfDuplicates       | Number of text (title + body) duplicates across the entire Implio team                                                                                                                                                                                                                                       | Integer  | 3           |
| $images[N].duplicateCount | Number of image duplicates for image N across the entire Implio team                                                                                                                                                                                                                                       | Integer  | 7           |
| <br><br><br> $images.duplicateCount    | Combined number of image duplicates for all images in the item, across the entire Implio team.<br><br>For instance, should an item have 2 images with **$images[0].duplicateCount** having a value of 7 and **$images[1].duplicateCount** having a value of 5, **$images.duplicateCount** will have a value of 12. | Integer  | 12          |

#### Customer-specific variables
In addition to the built-in variables listed above, it is also possible to send in custom parameters. A custom parameter must be prefixed with $$ to avoid naming collisions with present and future built-in variables.

Examples:
- $$fueltype
- $$facebookId
- $$longitude

## Word boundaries
Word boundaries are respected for Strings, but not for Regular Expressions.

### Examples
Given $text having a value of "*Hello friend how are you?*":

| Expression | Result |
|-------------|--------|
| $text CONTAINS "friend" | true |
| $text CONTAINS "fri" | false |
| $text CONTAINS /fri/ | true |

## Case sensitivity
String matches ignore case but Regular Expressions are case sensitive, unless the **/i** flag is specified.

### Examples
Given $text having a value of "*Hello friend how are you?*":

| Expression | Result |
|-------------|--------|
| $text CONTAINS "**hello**" | true |
| $text CONTAINS "**HELLO**" | true |
| $text CONTAINS /**hello**/ | false |
| $text CONTAINS /**hello/i** | true |

## Comments
Expressions allow comments to be inserted using the **#** delimiter. Both line and inline comments are supported:

**#This is a comment**

$text CONTAINS /regex/ **# This is another comment**