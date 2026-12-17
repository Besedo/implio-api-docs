---
title: "BLANG data types"
stoplightId: "bedetgg41jocd"
---

# BLAG data types

### Data types

#### Integer
An Integer represents a whole number, without a fractional part.

Example: **42**

#### Number

A Number represents a numerical value, with or without a fractional part (i.e. integer or float).

Examples: **42**, **3.14**

#### Boolean

Boolean is a data type that can have either of two values: true or false.   
Example: **true**

#### String
A String represents a piece of text in between double quote characters.

Example: "**This is just a piece of text**"

#### Regular expression

Regular expressions can be used where a String value is expected. They can also be a part of an array.

Example: **/[a-z]*/**

Regular expressions support flags, so you can write: **/[a-z]*/i**.

The flag **g** for global search is implied by default.

#### Confusable

A word that is visually or semantically ambiguous due to the substitution of its characters with confusable characters—glyphs from different scripts (or even the same script) that look alike or nearly identical. These are only available through the use of confusable list.

Example: "**paypal**" can return "**ραyραl**", "**ⱣaყⱣaι**", "**𝖕𝖆𝖞𝖕𝖆𝖑**", "**ρᴀүρᴀʟ**"

#### Array

An Array represents an ordered collection of values associated with a single variable. Arrays are commonly encountered when working with image-related fields, where a single item can have multiple images, each with their own set of properties.

For example, `$images.tags` contains the aggregated tags across all images of an item. Individual image properties can be accessed using indexed notation such as `$images[0].tags`, `$images[1].tags`, etc.

> **Note:** Currently, array values such as `$images.tags` are stored internally as comma-separated strings. This means that the `CONTAINS` operator performs substring matching rather than exact element matching on these fields. Proper array-aware matching (e.g. `some`, `any`, `none`, `all` predicates) is planned for a future release.

#### List

Instead of comparing values one by one and creating long expressions, you can use lists to compare a variable against a list of String, Number, Regex or Confusable words. 

There are **3 types of lists**: 
* image lists (using the fingerprint or phash of an image)
* mixed list (using string, number or regex) 
* confusable lists (comparing latin character with similar letters accross all alphabet and symbols).

If the list is using Regex the operator should be CONTAINS and not EQUALS.

Lists can either be defined inline in your expressions, or created and populated using the Implio user interface and then referred to in your expression by their name.

| **Sample expression** | **Equivalent using an inline List** | **Equivalent using a named List** |
|------------------------|------------------------------------|----------------------------------|
| $ip EQUALS "24.8.52.249" OR $ip EQUALS "212.97.3.45" | $ip EQUALS (**"24.8.52.249", "212.97.3.45"**) | $ip EQUALS **@blacklistedUsers** |
| $title CONTAINS "hello" OR $title CONTAINS "hallo" OR $title CONTAINS "ola" | $title CONTAINS (**"hello", "hallo", "ola"**) | $title CONTAINS **@greetings** |
| $text CONTAINS /dog(s)?/ OR $text CONTAINS /cat(s)?/ | $text CONTAINS (**/dog(s)?/, /cat(s)?/**) | $text CONTAINS **@animals** |
| $body CONTAINS "hello" OR $body CONTAINS "bye" | $body CONTAINS (**"hello", "bye"**) | $body MATCH **@greetings** |