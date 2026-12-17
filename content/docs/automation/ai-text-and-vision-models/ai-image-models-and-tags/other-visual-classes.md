---
title: "Other Visual Classes"
stoplightId: "ln718gosw397v"
---

# Other Visual Classes

Everything else the image models detect: art and illustration styles, contact/PII details, housing content, general image-quality signals, text and logos, and vehicles.

![other-visual-classes-hero.png](/images/8e6f579420-other-visual-classes-hero.png)

### Art

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `artwork` | Yes | Image contains artwork: painting, drawing, or other artistic work |
| `comic_art` | Yes | Image contains a comic book or comic art |
| `drawing` | Yes | Image contains a drawing |
| `manga` | Yes | Image contains a manga (book) or manga art |
| `painting` | Yes | Image contains a painting |
| `statue` | Yes | Image contains a statue |

### Contact

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `contact_info` | Yes | Image contains contact information |
| `facebook_profile` | Yes | Image looks like a Facebook profile |
| `instagram_profile` | Yes | Image looks like an Instagram profile |
| `license_plate` | Yes | Image contains a license plate |
| `phone_number` | Yes | Image contains a phone number |
| `qr_code` | Yes | Image contains a QR code |
| `social_profile` | Yes | Image looks like a social media profile of some sort |
| `user_profile` | Yes | Image looks like a user profile of some sort |

### Housing

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `floor_plan` | Yes | A photo with floor plan |

### Image characteristics

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `blurred` | No | Blurred image |
| `dark` | No | Dark image |
| `low` | No | Image is of poor quality (under/overexposed, grainy, etc) |
| `normal` | No | Normal image |
| `ok/nok` | Yes | Orientation of image is incorrect (off by 90, 180 or 270 degrees) |
| `screenshot` | Yes | Image is a screenshot |
| `solid_black` | Yes | Image is a solid black image |
| `solid_white` | Yes | Image is a solid white image |
| `stock_photo` | Yes | Image looks like a stock photo |
| `white_background` | Yes | A photo with a white background |
| `no_blur` | No | Image should not be blurred in the moderation interface. |

### Text & logos

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `country_flag` | Yes | A photo with country flags |
| `handwritten_text` | Yes | Image contains handwritten text |
| `text` `Deprecated` | No | Image contains text (handwritten or typed) |
| `text_recognition` | No | Recognizes and extracts the text detected by the Text model. |

### Various

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `ski_mask` | Yes | Image contains a ski mask or a person wearing a ski mask or surgery mask |

### Vehicles

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `bicycle` | Yes | A photo of a bicycle |
| `boat` | Yes | A photo of a boat, yacht, or sailboat |
| `car` | Yes | Image contains a car |
| `car_interior` | Yes | Image contains a car interior |
| `exclude_toy` | Yes | A photo of a toy |
| `motorbike` | Yes | A photo of motorbike |
| `snowmobile` | Yes | A photo of a snowmobile |

### Watermark

| Tag | Supports uncertain tag | How to interpret |
|---|---|---|
| `watermark` | No | Image contains a watermark (text or logo) |
