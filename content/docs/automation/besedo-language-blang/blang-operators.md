---
title: "BLANG operators"
stoplightId: "9o9xvrtmld9i8"
---

# BLAG operators

## Comparison operators
The following comparison operators are available for your expressions. These can be combined at will using logical operators.


| **Left operand type** | **Operator** | **Right operand type(s)** | **Description (true if...)**                                                                                           | **Example**                                                                     |
| --------------------- | ------------ | ------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| $variable             | <            | Number                    | Variable is less than Number.                                                                                          | $price < 1000                                                                   |
| $variable             | <=           | Number                    | Variable is less than or equal to Number.                                                                              | $price <= 1000                                                                  |
| $variable             | >            | Number                    | Variable is greater than Number.                                                                                       | $price > 1000                                                                   |
| $variable             | >=           | Number                    | Variable is greater than or equal to Number.                                                                           | $price >= 1000                                                                  |
| $variable             | **BETWEEN**  | Number range              | Variable is in the Number range.                                                                                       | $price **BETWEEN** 100 - 200                                                        |
| $variable             | **EQUALS**   | String, Number, Boolean   | Variable is equal to value.                                                                                            | $price **EQUALS** 9.99 <br> $categoryName EQUALS "Cars"                             |
| $variable             | **EQUALS**   | Text List                 | Variable is equal to one or more values in List.                                                                       | $categoryName **EQUALS** ("Cars", "Electronics")                                    |
| $variable             | **CONTAINS** | String                    | Variable contains the String subsequence. <br>See *Word matching* section for more info about how strings are matched. | $title CONTAINS "Certified"                                                     |
| $variable             | **CONTAINS** | Regex                     | Variable matches the Regex.                                                                                            | $body CONTAINS /whatsapp/                                                       |
| $variable             | **CONTAINS** | Text List                 | Variable contains one or more String values in List, or matches one or more Regex in List.                             | $text **CONTAINS** ("CE", "Certificate", /conform/)   <br> <br>$ip **CONTAINS** @blacklistedIPs |
| $variable             | **CONTAINS [x,y]** | String, Regex, Text List                | Variable contains or matches between x and y occurrences of String/Regex value(s). <br> <br> Either x or y can be omitted to specify only a lower or upper boundary| <br> <br> $text **CONTAINS [3,]** @badWords    |
| $variable             | **CONTAINS {unique=true} [x,y]** | Text List                |  Variable contains or matches between x and y unique occurrences of String/Regex values.|  $body **CONTAINS {unique=true} [2,]** ("audi", "bmw", /mercedes(-benz)?/, "peugeot", "renault")   |
| $variable             | **MATCH** | Confusable List            |  Variable contains one or more String values in Confusable List, or matches one or more Regex in Confusable List.| <br> $body **MATCH** @confusableList   |
| $images.fingerprint           | **SIMILAR** | 	Image List          |  Images are similar to a list of images.|  $images.fingerprint **SIMILAR** @ScammerPicturesList  |

## Logical operators

Expressions can be combined using AND and OR operators. The evaluation order can be prioritized using parentheses ( ).

By default, AND has a higher priority than OR. This mean that a OR b AND c will be evaluated as a OR (b AND c)

Expressions can also be negated using NOT.

### Examples

- $categoryName EQUALS "Cars" **AND**  $price < 1000
- $title EQUALS "hello" **AND NOT** ($body CONTAINS @badWords **OR** $body CONTAINS @contactInfo)

## Operator negation

The following operators can be negated by adding **NOT** in front of them:

- **NOT BETWEEN**
- **NOT EQUALS**
- **NOT CONTAINS**
- **NOT MATCH**
- **NOT SIMILAR**

The following expressions are strictly equivalent:

|  |  |
|-------------|-------------|
| **NOT** ($price **BETWEEN** 0 - 10) | $price **NOT BETWEEN** 0 - 10 |
| **NOT** ($title **EQUALS** "hello") | $title **NOT EQUALS** "hello" |
| **NOT** ($body **CONTAINS** "whatsapp") | $body **NOT CONTAINS** "whatsapp" |
| **NOT** ($body **MATCH** @confusableList) | $body **NOT MATCH** @confusableList |
| **NOT** ($images.fingerprint **SIMILAR** @ScammerPicturesList) | $images.fingerprint **NOT SIMILAR** @ScammerPicturesList |

## Other operators

### Checking whether a variable is defined

You can check whether a variable is defined and has a value different from null, using the EXISTS operator.

It works both with built-in and customer-specific variables.

#### Examples

- EXISTS ($price)
- NOT EXISTS ($$fraudScore)

### Testing the length of a string

You can test the length of a variable using the LENGTH operator.

It works both with built-in and customer-specific variables.

#### Examples

- LENGTH ($body) < 160
- LENGTH ($$myCustomField) > 0

### Comparing variables

You can compare two variables by using them on both sides of the EQUALS operator.

#### Examples

- $title EQUALS $body
- $text.languageDetected NOT EQUALS $text.languageExpected

## Velocity variables

Blang supports velocity variables that allow you to write rules based on the submission behavior of a user over time. These variables are computed automatically by Implio and can be used in any rule expression.

| **Variable** | **Type** | **Description** |
|---|---|---|
| $approvedInARow | Integer | The number of consecutive items from the same user that have been approved. Resets to 0 when an item is refused. |
| $refusedInARow | Integer | The number of consecutive items from the same user that have been refused. Resets to 0 when an item is approved. |

### Examples

- $refusedInARow >= 3 — matches when a user has had 3 or more items refused in a row
- $approvedInARow >= 10 AND $price > 5000 — matches trusted users posting high-value items

## User-agent variables

When items are submitted via the API, Implio can capture and parse the user-agent string of the end user. The following variables are available for use in Blang rules:

| **Variable** | **Type** | **Description** |
|---|---|---|
| $user.agent | String | The full user-agent string of the end user. |
| $client.version | String | The parsed version of the client application (e.g. "15.2.1"). |
| $client.major | String | The major version number of the client application (e.g. "15"). |
| $client.type | String | The type of client (e.g. "browser", "mobile app"). |

To use these variables, the `user.agent` field must be included in the API request payload when submitting items.

### Examples

- $client.type EQUALS "browser" — matches items submitted from a web browser
- $user.agent CONTAINS "bot" — matches items submitted by a bot user-agent

## Comments in Blang expressions

You can add comments to your Blang expressions to document the intent of a rule or leave notes for other team members. Comments are ignored during rule evaluation.

> **Note:** Rules that contain comments will open in **Advanced mode** in the rule editor.