Hello Developers,

Thank you for your interest in creating stickers for WhatsApp. Here are some important things for you to know.

## August 30, 2019, New field added to indicate sticker changes
We are trying to improve the experience for stickers apps for Android. The communication between sticker apps and WhatsApp on Android relied on ContentProvider. There have been some problems with ContentProvider not being accessible in some phones, e.g. Samsung, Asus, especially during battery saving mode. This resulted in users posting negative comments on your play store reviews. There also have been issues around slow loading in stickers. As such, WhatsApp is going to cache stickers when the user adds them as opposed to fetching from sticker apps when the user opens sticker picker. This will speed up the loading process and alleviate the ContentProvider problem. As such, WhatsApp needs to know when your app has new content to update the cache.

An update was pushed to Android version of the sample app. This app added "image_data_version" as new field. In order for WhatsApp to update the cache, whenever your app has changed the stickers please update "image_data_version" value, and WhatsApp will re-cache your stickers. Please see https://github.com/WhatsApp/stickers/blob/master/Android/README.md#modifying-the-contentsjson-file for more details. 

We constantly push changes to this repo with bug fixes and other improvements, we encourage you to get the latest updates from our repo from time to time so that your app work best.
