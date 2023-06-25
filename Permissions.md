# Settings
Here we will only discuss the versions supported by the latest Flutter stable (`Android >= 21`, `iOS >= 11`).  
Also, there may be changes in the specifications.

## Android

In `Android <23`, Write permissions to the gallery app are allowed by default.

In `Android >=23 && <29`, Writing to the gallery app requires the explicit statement  
`<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />` in the _AndroidManifest.xml_.

In `Android >=29`, Write permissions to the gallery app are allowed by default. Google says
> On devices that run Android 10 or higher, you don't need storage-related permissions to access and modify media files that [your app owns](https://developer.android.com/training/data-storage/shared/media#app-attribution), including files in the MediaStore.Downloads collection. If you're developing a camera app, for example, you don't need to request storage-related permissions to access the photos it takes, because your app owns the images that you're writing to the media store.  

> **💡**
In older articles and projects, sometimes it is written to add the `android:requestLegacyExternalStorage="true"` key.
This was added as a temporary measure when Google changed the system regarding storage 
and its permissions in Android 10, and is basically unnecessary.



### Docs
- [Request necessary permissions](https://developer.android.com/training/data-storage/shared/media?hl=ja#request-permissions)

## iOS

In `iOS >=11`, Write permissions to the gallery app requires the explicit statement  
`<key>NSPhotoLibraryAddUsageDescription</key>` in the _info.plist_.  

### Docs
- [Delivering an Enhanced Privacy Experience in Your Photos App](https://developer.apple.com/documentation/photokit/delivering_an_enhanced_privacy_experience_in_your_photos_app)
- [NSPhotoLibraryAddUsageDescription](https://developer.apple.com/documentation/bundleresources/information_property_list/nsphotolibraryaddusagedescription)
- [requestAuthorization(for:handler:)](https://developer.apple.com/documentation/photokit/phphotolibrary/3616053-requestauthorization)

# Dialogs

## Android
Talks about the version to which access is not granted by default (`Android >=23 && <29`).  
It will appear until the user checks the "Never show again" box in the dialog  
and chooses to reject it, or until the user chooses to reject it from the app settings.

## iOS
Basically, it appears only once. Apple says
> By default, the system automatically prompts the user to update their limited-library selection once per app life cycle. This automatic presentation isn’t the preferred user experience for most apps. Instead, apps need to suppress the automatic prompt and present it programmatically.

### Docs
- [Present the Limited-Library Selection Interface](https://developer.apple.com/documentation/photokit/delivering_an_enhanced_privacy_experience_in_your_photos_app#3695528)

