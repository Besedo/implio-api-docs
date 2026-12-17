---
title: "Create and manage lists"
stoplightId: "iksvx6adds251"
---

## How to Create and Manage Lists

This article will teach you all you need to know about lists.

### Types of lists

Implio supports three types of lists, each managed in its own tab under the **"Automation"** menu:

- **Text Lists** — contain keywords, strings, numbers, and/or regular expressions. Used with the `CONTAINS` and `EQUALS` operators in Blang rules.
- **Image Lists** — contain image perceptual hashes (phash). Used with the `SIMILAR` operator to match images against a set of known images.
- **Confusable Lists** — contain words that should be matched against confusable variants (visually similar characters from different scripts). Used with the `MATCH` operator.

When creating a new list, select the appropriate type from the dropdown.

### Managing lists

Go to the **"Automation"** menu and choose **"Lists"** to create a new list.

![Screenshot 2025-11-11 155224.png](/images/8f68a460c6-screenshot-2025-11-11-155224.png)

By default, this page will display all the lists that are currently available. These can easily be filtered by using the search box. Just start typing in the search box, and the table will automatically update itself and show only the lists matching the letters or words that you are searching for.

Every column is sortable and you can change the order of the lists displayed by clicking on any one of the column header.

The list view also supports **column filtering** similar to spreadsheet applications, allowing you to filter lists by specific column values (e.g., filter by list type). Items within lists can also be **sorted** for easier browsing.

![Screenshot 2025-11-11 155359.png](/images/32e08fb2fb-screenshot-2025-11-11-155359.png)

### Adding a list

Add a list by choosing **"New list"** from the lists management view. This will redirect you to the creation page for lists.

Specify a name, description (*optional but recommended*) and the keywords, ***[regular expression](How-to-write-automation-rules-using-BLANG.md)***, or sentences for your list.

### Editing a list

Press any list in the table to get redirected to a page where you can edit the list parameters.

Here you can edit the description, or add and remove keywords. To edit specific keywords in the list, delete the item that you want to change and create a new one in the format that you need.

It is not possible to edit the name field as that can be used by **"rules".** If you still want to edit a name, you need first to verify that there isn't any rule that are using it, then delete the list and create a new one with the new name.

### Comments on list entries

Each entry in a list can have an optional **comment** field. This is particularly useful for documenting the intent of complex regular expressions or explaining why a specific keyword was added. Comments help other team members understand the purpose of each entry when working on shared lists.

### Deleting a list

You can delete lists from the list management view by clicking on the cross icon in the table next to the list that you want to delete.

Before deleting a list, ensure that it isn't used in any of the rules created.

### Importing keywords to a list

You can bulk-import keywords into a list rather than adding them one by one. This is useful when migrating entries from another system or adding a large batch of keywords at once.

### Quick add to list from the moderation interface

When reviewing items in the manual moderation interface, moderators can quickly add values to lists without leaving the moderation view:

- **Text values**: Hover over editable user information fields (such as username, email address, or phone number) to reveal a quick add icon. Click it to add the value directly to a text list.
- **Image phash**: Hover over an image to reveal a quick add icon. Click it to add the image's perceptual hash directly to an image list.

This streamlines the process of building and maintaining blacklists while moderating.