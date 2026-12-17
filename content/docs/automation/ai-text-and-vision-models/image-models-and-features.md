---
title: "Image models and features"
stoplightId: "si9gj5f89qj7f"
---

## Image Vision (AI) models and features
Implio comes with a wide range of Image Vision models. These models allow you to make sense of user-generated images and handle their moderation specifically, based on what they contain.
![image-vision-hero.png](/images/d295cfa1a0-image-vision-hero.png)

This page describes all available models and how to use corresponding predictions.

### Types of model

There are 2 types of models: **classification** and **detection** models
- **Classification models** yield predictions on the entire image. For example, the image contains **NSFW** or **weapon(s)**. An example of the low quality model is:
  ![image.png](/images/e416db5e34-low-quality.png)

- **Detection models** on the other hand detect individual objects/elements in the image. For example, an **email** or **text** was detected:
![image (1).png](/images/613b7b91e5-ocr.png)

Detection models come with additional features – see the [Detection models features](#detection-models-features) section below for more information on how to use their unique features.

### Making use of predictions in automation rules

This section describes how to leverage the output of the above-listed models.

#### Image tags

Each of the above-listed models can output one or several image tags, for each of the images contained by an item item submitted to Implio for moderation.

These tags are exposed via the following BLANG variables:
- **$images[0].tags**
- **$images[1].tags**
- …

These tags can then be queried using the **CONTAINS** operator. For instance, you can determine whether the first item's image contains nudity or is suggestive using the following expression:

  `$images[0].tags CONTAINS ("nudity", "suggestive")`

In addition, the **$images.tags** variable contains the concatenation of tags across all images of an item.

For instance, the following expression checks whether any of the item's images contains nudity or is suggestive:

  `$images.tags CONTAINS ("nudity", "suggestive")`

Those tags are calibrated for high precision (precision is typically around 90%). In other words, you should get a relatively low proportion of false positives.

A detailed list of tags can be found in the [Image Vision (AI) page](AI-image-models-overview.md).

#### The `no_blur` tag

Images can be tagged with a `no_blur` tag, which indicates that the image should not be blurred in the moderation interface. This tag is now available as a Blang variable and can be used in automation rules:

  `$images.tags CONTAINS "no_blur"`

### Uncertain image tags

In addition, image models will output specific tags when the confidence of the prediction is low.

Those tags are exposed via **$images[0].uncertain_tags**, **$images.uncertain_tags** and **$images.uncertain_tags** automation variables.

They are used in the exact same way as regular (high precision) image tags.  
For instance, the following expression will match lower-precision nudity or suggestive images:

 `$images[0].uncertain_tags CONTAINS ("nudity", "suggestive")`

You should use uncertain tags if you need maximum recall (i.e. catch as many images containing the notion you are looking for) at the expense of precision. In other words, you will get a higher proportion of false positives using uncertain tags compared to normal (high-precision) tags.

Uncertain tags are typically sent for manual review, so moderators can have a closer look at images and determine how corresponding items should be handled.

You can create separate automation rules for normal and uncertain image tags and set different actions for them. For instance, you could automatically reject items with normal tags, and send those with uncertain tags to a manual moderation queue for closer inspection. 

### Detection models features

Unlike classification models which predict whether the entire image contains the desired notion, detection models detect individual objects within images.

Additional pieces of information – object count and area – are available via specific automation variables.

#### Optical Character Recognition variables

OCR allows additional variables to be used, merging some concept of images and text detection. Consequently OCR can use the text variable LENGTH.

| Variable name | Possible values | Description |
|----------------|----------------|--------------|
| `$images[n].text.ocr` | `string` | Contains the characters recognized in image **n**. <br> Example: `$images[2].text.ocr` contains "Hello". |
| `$images.text.ocr` | `string` | Contains the characters recognized in all images that the item contains. <br> This is the concatenation of the above `$images[n].text.ocr` variables, each separated by a line break: <br><br> `$images[1].text.ocr` contains "Bonjour" <br> `$images[2].text.ocr` contains "Hello". |

Sample rule expressions

For instance, the following expression will match any string of text on any pictures that are 30 or more characters long:

  ` LENGTH($images.text.ocr) >= 30`

The following expression will match any picture containing 6 or more digits:

  `$images.text.ocr CONTAINS /\d{6,}/`

#### Text detection area and count variables

In addition to OCR text recognition, text detection results are also exposed as area and count variables:

| Variable name | Possible values | Description |
|---|---|---|
| `$images.text.area` | `float [0-1]` | Total area (as a proportion of the image) covered by detected text, aggregated across all images. |
| `$images.text.count` | `integer` | Total number of text regions detected across all images. |
| `$images[n].text.area` | `float [0-1]` | Area covered by detected text in image at index `n`. |
| `$images[n].text.count` | `integer` | Number of text regions detected in image at index `n`. |

Sample rule expressions:

- `$images.text.count > 0` — matches items where at least one image contains detected text
- `$images[0].text.area > 0.5` — matches items where the first image has more than 50% of its area covered by text

#### Object count

The number of objects detected on images are exposed via the following variables:   

| Variable name | Possible values | Description |
|----------------|----------------|--------------|
| `$images[n].<tag>.count` | `integer` | Number of <**tag**> objects detected in image **n**. <br> For instance, **$images[0].face.count** will contain the number of faces detected in the first item's image. |
| `$images.<tag>.count` | `integer` | Number of <**tag**> objects detected across all of the item's images. <br> For instance, considering an item with 2 images containing 3 faces each, **$images.face.count** will equal 6. |

#### Object area

The following variables can be used to match images based on the proportion represented by <**tag**> object(s) over the total image area.

The area for a given tag object (e.g. a face) is calculated as the number of pixels represented by the object's bounding box, divided by the total number of pixels that the image contains. The result is a float number comprised between 0 and 1. 

| Variable name | Possible values | Description |
|----------------|----------------|--------------|
| `$images[n].<tag>.area` | `float [0-1]` 0 if image **n** doesn't contain any `<tag>`  object. | Proportion of image area represented by **all** `<tag>`  objects in image **n**. <br> For instance, if image 0 contains two faces, one representing 10% of the image area and the other 5%, then <br> `$images[0].face.area will equal 0.15`. |
| `$images[n].<tag>.minObjectArea` | `float [0–1]`<br>n/a (no value) if image *n* doesn't contain any `<tag>` object | Proportion of image area represented by the **smallest** `<tag>` object in image *n*.<br>For instance, if image 0 contains two faces, one representing 10% of the image area and the other 5%, then:<br>``$images[0].face.minObjectArea = 0.05`` |
| `$images[n].<tag>.maxObjectArea` | `float [0–1]`<br>n/a (no value) if image *n* doesn't contain any `<tag>` object | Proportion of image area represented by the **largest** `<tag>` object in image *n*.<br>For instance, if image 0 contains two faces, one representing 10% of the image area and the other 5%, then:<br>``$images[0].face.maxObjectArea = 0.1`` |
| `$images.<tag>.area` | `float [0–1]`<br>0 if none of the item's images contain a `<tag>` object | Average area represented by `<tag>` objects **across all** of the item's images.<br>For instance, if an item contains 2 images with one face in each, representing respectively 10% of the first image area and 5% of the second image area, then:<br>``$images.face.area = 0.075`` |
| `$images.<tag>.minArea` | `float [0–1]`<br>0 if none of the item's images contain a `<tag>` object | **Minimum** area represented by a `<tag>` object **across all** of the item's images.<br>For instance, if an item contains 2 images with one face in each, representing 10% of the first image area and 5% of the second image area, then:<br>``$images.face.minArea = 0.05`` |
| `$images.<tag>.maxArea` | `float [0–1]`<br>0 if none of the item's images contain a `<tag>` object | **Maximum** area represented by a `<tag>` object **across all** of the item's images.<br>For instance, if an item contains 2 images with one face in each, representing 10% of the first image area and 5% of the second image area, then:<br>``$images.face.minArea = 0.10`` |

Sample rule expressions

For instance, the following expression will match items whose first image has text objects representing over 50% of the total image area:

`$images[0].text.area > 0.5`

Similarly, the following expression will match items where the largest text object across all item's images represents over 50% of the image where it is found:

`$images.text.maxArea > 0.5`