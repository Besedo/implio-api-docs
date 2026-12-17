---
title: "Reverse image search"
stoplightId: "rjbz0d5tk0mx9"
---

## How does reverse image search work

![reverse-image-search-hero.png](/images/eae08b13bd-reverse-image-search-hero.png)

### Introduction

Reverse image search lets Implio check whether an image submitted by one of your users has already appeared somewhere else on the internet. This is useful for spotting content such as:
- stock photos passed off as original listing photos
- stolen or reused images
- images already known to be associated with scams

Reverse image search needs to be enabled for your organization — if you're not sure whether it's active for your team, check with your **Besedo representative**.

### How it works

When reverse image search is enabled, each image on an incoming item is checked against TinEye's index of images found elsewhere on the web (for example on stock photo sites, other marketplace listings, social media posts, or lists of known scam imagery). For every image, Implio records how many matches were found and how many backlinks (URLs where a matching image was found) those matches point to.

### Reverse image search variables

The results are exposed as BLANG variables that you can use directly in your automation rules:

| **Variable** | **Description** | **Type** | **Example** |
|---|---|---|---|
| $images.reverseSearch.totalMatches | Total number of reverse image search matches found across all images in the item. | Integer | 5 |
| $images.reverseSearch.totalBacklinks | Total number of backlinks (URLs where matching images were found) across all images. | Integer | 12 |
| $images[n].reverseSearch.matches | Number of reverse image search matches found for the image at index `n`. | Integer | 3 |
| $images[n].reverseSearch.backlinks | Number of backlinks found for the image at index `n`. | Integer | 7 |

#### Examples

- `$images.reverseSearch.totalMatches > 0` — matches items where at least one image has been found elsewhere on the internet
- `$images[0].reverseSearch.matches >= 5` — matches items where the first image has 5 or more matches, a useful signal for flagging likely stock or stolen photos
- `$images.reverseSearch.totalBacklinks > 20` — matches items whose images are backed by a large number of external URLs, which can indicate a widely-reused image

By selecting the rule's action, you can choose whether items matching these conditions are sent to manual moderation or refused automatically, the same as with any other automation rule.

### Related articles

- [Text and Image vision in BLANG](BLANG-AI-image-text.md)
- [How to write automation rules using BLANG](How-to-write-automation-rules-using-BLANG.md)
- [Image Vision (AI) models and features](Automation/Image-Vision-(AI)-models-and-features.md)
