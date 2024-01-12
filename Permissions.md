# Overview

iOS requires additional permissions to save to an album. You should make sure it is worth it.
|             | Android | iOS and macOS | Windows |
|-------------|---------|-----------|------------|
| Just put | WRITE_EXTERNAL_STORAGE | NSPhotoLibraryAddUsageDescription or NSPhotoLibraryUsageDescription (limited, all) | _ |
| Put to album ur app created (will create)| WRITE_EXTERNAL_STORAGE | NSPhotoLibraryUsageDescription (limited, all) | _ |
| Put to album created by users or other apps | ❌ | NSPhotoLibraryUsageDescription (all) | _ |

In iOS and macOS, it is not possible to save media to an album using only `NSPhotolibraryAddUsageDescription`. This is a swift limitation. If you have any complaints, please make a request to swift. 

`Gal.hasAccess(toAlbum: true)` returns `true` when `NSPhotoLibraryUsageDescription` is `limited` or `all`. If you want to put media in an album created by users or other apps, you should avoid using `Gal.hasAccess` for confirmation.

> **🚨**
If you try to save media in an album created by users or other apps with `NSPhotoLibraryUsageDescription` set to `limited`, `gal` will create a new album since it cannot reference that album.

# Settings
Here we will only discuss the versions supported by the latest Flutter stable (`Android >= 21`, `iOS >= 11`).  
Also, there may be changes in the specifications.

## Android

In `Android <23`, Write permissions to the gallery app are allowed by default.

In `Android >=23 && <=29`, Writing to the gallery app requires the explicit statement  
`<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
                 android:maxSdkVersion="29" />` in the _AndroidManifest.xml_.

In `Android >29`, Write permissions to the gallery app are allowed by default.

### Docs
- [Request necessary permissions](https://developer.android.com/training/data-storage/shared/media#request-permissions)
- [uses-permission](https://developer.android.com/guide/topics/manifest/uses-permission-element)
- [api-level](https://feel-log.net/android/developer/api-level)

## iOS and macOS

In `iOS >=11`, Write permissions to the gallery app requires the explicit statement  
`<key>NSPhotoLibraryUsageDescription</key>` in the _info.plist_.

In `iOS >=14` and `macOS` , Apple's "Enhanced Privacy Experience" recommends using 
`<key>NSPhotLibraryAddUsageDescription</key>` for write-only.

Even for write-only use, `<key>NSPhotoLibraryUsageDescription</key>` is required to save to an album.

### Docs
- [Delivering an Enhanced Privacy Experience in Your Photos App](https://developer.apple.com/documentation/photokit/delivering_an_enhanced_privacy_experience_in_your_photos_app)
- [NSPhotoLibraryAddUsageDescription](https://developer.apple.com/documentation/bundleresources/information_property_list/nsphotolibraryaddusagedescription)
- [requestAuthorization(for:handler:)](https://developer.apple.com/documentation/photokit/phphotolibrary/3616053-requestauthorization)

# Dialogs

## Android
Talks about the version to which access is not granted by default (`Android >=23 && <29`).  
It will appear until the user checks the "Never show again" box in the dialog  
and chooses to reject it, or until the user chooses to reject it from the app settings.

## iOS and macOS
Due to Apple restrictions, it can basically only be displayed once.

### Docs
- [Present the Limited-Library Selection Interface](https://developer.apple.com/documentation/photokit/delivering_an_enhanced_privacy_experience_in_your_photos_app#3695528)

