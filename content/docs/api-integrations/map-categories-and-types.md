---
title: "Map categories and types"
stoplightId: "tq7gr6dszs383"
---

## How to map Categories and Types

### Categories and types

The behaviour of category and type attributes in Implio is the same and so is the logic to map it them internally with your system.

By default, Implio has neither categories nor types configured, you can still send us new items via the API with the categories or types of your choice but the moderators will not be able to change these values from the manual moderation interface.

In order to be able to edit categories or types in the manual moderation UI we need to know what are the possible values these attributes can take.

### Mapping

It is possible to configure a custom list of values to display based on your needs. Along with these values, you can also provide us with IDs to use.

At the API level, for each decision that we send back to you, we will provide you with the value and the id of the type and the category selected for the item. This is true whether these attributes are edited in moderation or not. As we are directly using your IDs, you can directly save the information in your database without having to add an additional layer of logic that does the mapping.


