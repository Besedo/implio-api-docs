---
title: "Automation capabilities of Implio"
stoplightId: "xoygzb0a4to2s"
---

## What are the automation capabilities of Implio

### Overview

Automation allows you to leverage the full power of Implio. You can automatically approve, refuse or send items to manual review, as well as highlight certain words and add notes to the manual review panel.

Implio offers multiple solutions for automated moderation which can be used together or not.

### Rules

Rules consist of an expression and an action, our rule creation interface lets you create expressions that specify what attributes you want to analyse automatically in your content and what are the values you want to compare these attributes with. Rules also let you specify what decision you want to apply: approve, refuse or send to manual moderation.

For instance, you can use rules to specify that you want to find all items that contain "trabant" in the title, "mint condition" in the body and with a price between 1000 and 10000 euros. If any item is found, you can decide to automatically send it for human moderation.

Additionally, you can use rules to highlight text in the manual moderation queue or to add notes that can be useful for the human moderator.

Finally, you can create as many rules as you want, Implio will test every incoming item against all the active rules in order to find a match and make a decision. If multiple rules match a same item, the orchestration will then define what is the final moderation decision to apply to your content.

[***Read more about Rule Expression***](Product_tour/Key-Concepts.md)

[***Read more about Orchestration***](How-does-automation-work.md)

### Lists

Lists are used to facilitate the management and improve the clarity of rules. Lists can include keywords, sentences, regular expressions or even IP addresses, phone numbers, e-mail addresses, user IDs, ...

Lists on their own don't take any actions automatically unless used by a rule. So based on how they are used in a rule, they can be used to whitelist or blacklist some item or simply to provide the list of keywords to highlight in the text.

Finally, lists can be used in more than one rule at a time, enabling an easier maintenance.

[***Read more about lists creation***](How-does-automation-work.md)

### Machine Learning

Implio can use historical data and apply decisions automatically on new incoming items based on previous. The models are customised for your needs so you will need to provide us with a suitable dataset containing previously moderated items and their decisions. 

Additionally, we also have a set of tools that work out of the box which can for instance help you detect automatically the language of your content, if it contains an URL, an e-mail address, a phone number, ...

Finally, as it relies on historical data, machine learning isn't enabled by default when a new team is created in Implio. Feel free to get in touch with us if you are interested in this technology.

### Computer vision

Similarly to machine learning, we can learn from historical data in the form of images. All we need is a suitable dataset containing images and the decisions applied to them so that we can build a model customised to your moderation needs.

We are currently testing generic models which provides out-of-the-box features for common moderation problems, so get in touch with us if you are interested about this work.

Again, as it relies on historical data, computer vision isn't enabled by default when a new team is created in Implio. Contact us to enable it for your team.
