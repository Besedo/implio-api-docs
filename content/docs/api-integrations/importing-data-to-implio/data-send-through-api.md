---
title: "Data send through API"
stoplightId: "7uowt6nd5jwx2"
---

## What data can I send through API

### Overview 

Implio's API structure accepts by default a set of item properties. These properties are organised into 4 sections in a JSON object: `root level, content, location` and `users`. These sections enable us to group the information together in the user interface.

For the JSON to pass the validation process by the API gateway, 3 properties are mandatory, `the item id, title` and `body,` all other properties are optional. Also, should you have some data that you want to send but it doesn't really fit any of the provided property, you can use customer specific fields. 

It’s recommended to send your data to Implio both when the content must be moderated for the first time or when changes to the content were made.

***[Read more about the list of properties accepted by our API](/api/#ad-format)***

### JSON Format

Details of each properties that can be placed in a specific section in the structure can be find in the ***[API documentation](http://www.implio.com/api-documentation/#structure)***.

Also, depending on where the information is provided in the JSON it will be displayed in a specific place in the UI, see more about the position of the different elements in ***[this article](What-is-displayed-in-Implios-manual-moderation-interface.md)***.

#### Root level
At this level you can only place the ID you use internally to identify your item. This ID should be unique. You can also provide customer specific fields in this section, you will be able to create automation rules that make use of them but they will not be displayed by default in the manual moderation UI.

#### Content 
Place here information related to the content itself such as its title, body, category, etc. You can also place here customer specific fields, for the best user experience try to use them only for information related to the content. These can be used in automation rules that you created and are displayed in the manual moderation UI.

#### Location
Here you should put information related to the location of the item you send for instance the country, region, IP Address, ... You can also here place customer specific fields which have the same behaviour as for the content section 

#### Users
Finally in this last section, you will place information about the users, such as his username, user id, e-mail address, ... As for content and location you can also place customer specific fields here.

## How to send data that doesnt fit the default API JSON format

### Customer specific

JSON/Array 

No special character, or space

String

Numbers

Can be used for automation, all customer specific fields are shown in the UI except those sent in the root level.
