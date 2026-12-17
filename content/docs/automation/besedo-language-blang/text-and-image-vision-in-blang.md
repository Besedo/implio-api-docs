---
title: "Text and Image vision in BLANG"
stoplightId: "oxi2z63rbinol"
---

## AI features (Text Vision & Image Vision)

Implio comes with a number of built-in models that allow you to make sense of user-generated text and images, and make them actionable via a number of variables.

These are documented here:
- [Image Vision (AI) features](/docs/automation/ai-text-and-vision-models/image-models-and-features/)
- [Text Vision (AI) features](/docs/automation/ai-text-and-vision-models/text-models-and-features/)

### Per-team image model overrides

By default, image AI models are enabled globally for your organization. However, individual teams can now override the globally enabled image models to tailor the AI analysis to their specific needs. This allows different teams to use different sets of image models without affecting other teams in the same organization.

### OCR / Text detection variables

Implio can detect and extract text found within images using OCR (Optical Character Recognition). The results are exposed as Blang variables that you can use in your automation rules.

| **Variable** | **Type** | **Description** |
|---|---|---|
| $images.text.area | Number | The total area (as a proportion of the image) covered by detected text, aggregated across all images. |
| $images.text.count | Integer | The total number of text regions detected across all images. |
| $images[n].text.area | Number | The area covered by detected text in image at index `n`. |
| $images[n].text.count | Integer | The number of text regions detected in image at index `n`. |

#### Examples

- $images.text.count > 0 — matches items where at least one image contains detected text
- $images[0].text.area > 0.5 — matches items where the first image has more than 50% of its area covered by text

### The `no_blur` image tag

Images can be tagged with a `no_blur` tag, which indicates that the image should not be blurred in the moderation interface. This tag is now available as a Blang variable and can be used in automation rules.

#### Example

- $images.tags CONTAINS "no_blur"

### Reverse Image Search

Implio supports reverse image search powered by the TinEye API, allowing you to detect whether images in submitted items have been seen elsewhere on the internet. This is useful for identifying stock photos, stolen images, or known scam imagery.

For full details, see [How does reverse image search work](How-does-reverse-image-search-work.md)..