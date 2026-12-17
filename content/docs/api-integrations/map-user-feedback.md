---
title: "Map user feedback"
stoplightId: "jn0plvot0zzde"
---

## How to map user feedback

### User feedback

#### Default values

As with refusal reason, we provide default values of user feedback that the moderator can use to give tips to your users. Their meaning depends on what you want to make of them in your system and if you have no use for them internally, there is no need to map this information on your side.

After every moderation decision, we may provide also a user feedback via the API depending on whether the moderator picked a feedback or not during the moderation process. You can get this feedback through the result provided which include the id of the feedback provided.

You can then use this ID to trigger any type of event in your system.

ID | User feedback 
---|--------------
 pictureImprovements | Picture improvements
 suggestImprovements | Suggest improvements to user

### Custom user feedback

Our team can customise for you the user feedback available, unlike refusal reasons we can also configure them to use your own internal IDs, that way you aren't required to do any mapping on your side, you will always know that the IDs provided by Implio are the same as yours.


