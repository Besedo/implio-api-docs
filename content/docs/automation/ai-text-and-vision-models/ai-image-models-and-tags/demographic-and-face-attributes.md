---
title: "Demographic & Face Attributes"
stoplightId: "tyj2lmi1lxp08"
---

# Demographic & Face Attributes

Models that detect faces and infer attributes about the people in an image. Several of these models are **chained**: they only run — and only produce a tag — once a face has already been detected by the `Face` model. A `male`/`female` or `minor`/`adult` tag will never appear on an image where `face_detection` did not also fire.

![demographic-and-face-attributes-hero.png](/images/8060f26512-demographic-and-face-attributes-hero.png)

### Demographic

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `adult` | No | [Chained under face_detection] One of the faces detected looks like an adult |
| `child` | Yes | Image contains a child (face is not necessarily visible) |
| `face_detection` | No | Image contains a human face (face is visible) |
| `male, female` | No | [Chained under face_detection] One of the faces detected looks like a male/female |
| `minor` | Yes | [Chained under face_detection] One of the faces detected looks like a minor (less than 18 years old) |

### Faces

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `female_model` | Yes | Image looks like a photo of a female model |
| `male_model` | Yes | Image looks like a photo of a male model |
