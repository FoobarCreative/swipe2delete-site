# Swipe2delete product truth file

Check every product claim on this site against this file before it goes live. If a claim is not in "Does", do not make it.
Source: app source audit of `Foobar/dedupify/Deduplicator-iOS` (Swipe2delete target, version 1.9) on 2026-12-29.
Ric reviews this file. Items marked **[CHECK]** need his answer.

## Does

- iPhone and iPad app. Needs iOS 17 or later. Not on Mac, Vision Pro or Android.
- Swipe left to delete, swipe right to keep. There are also Delete and Keep buttons.
- Groups the library by calendar month (under year headers). The current month is not a group yet.
- Other groups: "On This Day" (same date in earlier years, free) and "Yesterday".
- Albums tab: Selfies, Screenshots, Videos and Live Photos smart albums, plus the user's own albums. Shared albums are not shown.
- Videos are included and play on the card. Live Photos are included but show as a still image.
- Tap the card to undo the last swipe.
- Swipes only mark photos. Nothing is deleted until the user taps "Delete N Items" on the review screen.
- Review screen: a grid of the whole set; tap a photo to switch it between keep and delete.
- Deletes with Apple's Photos API. iOS asks the user to confirm. Deleted items go to Recently Deleted for 30 days.
- Explains how to empty Recently Deleted in the Photos app.
- Shows progress per set (percentage, completed mark) and resumes the set in progress. Progress is saved on the device.
- Shows space freed per set and all time.
- Favourite (heart) a photo, bookmark it to a "Swipe2delete Bookmarks" album, crop and rotate, share.
- Year in review ("Wrapped"), only from 1 December to 15 January, free.
- Daily reminder notification.
- 40 languages (English plus 39).
- Photos stay on the device. The app does not upload photos.
- Free tier: swiping is unlimited. The first 4 delete batches are free, then one delete batch every 8 hours, or Premium for unlimited deletes and no ads.
- Premium is a subscription (plans set in RevenueCat, yearly plus monthly or weekly). A free trial exists. **[CHECK]** trial length (3 or 7 days).
- 34 million photos deleted (site figure, Ric's number).

## Does NOT (never claim)

- Find duplicates, similar photos or blurry photos. That is Dedupify.
- Sort by size, list the largest files or the largest videos.
- Compress videos.
- Empty Recently Deleted. Only the user can, in the Photos app.
- Delete only from the iPhone and keep the copy in iCloud. With iCloud Photos on, a delete syncs everywhere.
- Delete from iCloud.com or other devices directly. iCloud Photos sync does that.
- Back up photos, or clean contacts, calendars or messages.
- Play Live Photos, or use swipe up or down.
- Enhance photos itself. "Enhance with AI" opens the separate Pixelfix app.
- Widgets.
- "No analytics" or "nothing leaves your device": the app uses Firebase, Facebook SDK, Google Mobile Ads and RevenueCat, and sends counts (not photos).
- Free with no limits. Deletes are limited on the free tier.
- **[CHECK]** Lifetime purchase: supported in code but off by default in remote config. Is a lifetime or one-time purchase live for all users today? The site says "you can pay for it once". If not, that copy must change.
- Price numbers. Prices come from the App Store and change; do not quote them.
