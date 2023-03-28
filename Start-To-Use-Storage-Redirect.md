You can find explanations of various terms related to storage space in [Android Developer Documentation](https://developer.android.com/training/data-storage).

## Initial Configuration

New users can first apply the template to all third-party apps in need (or use the rules shared by others of course). The default template will redirect the app's access to the shared storage to their external cache. If some of the apps you use save useful data in the shared storage (for instance, the map app may save offline maps, and the translation app may save offline dictionaries), you need to open the settings of the corresponding app, and check "the app saves useful data in shared storage" option, as shown in the figure below. Later, you need either to manually migrate the files saved by these apps, or re-download them in these apps, which cannot be done automatically by Cleaner.

![1](https://user-images.githubusercontent.com/46047320/228210600-782dd6a8-ad41-425c-b55b-789bdc92d03d.jpg)

In this way, the initial configuration is complete.

## What Else?

After the initial configuration, you'll find that none of the apps can use the shared storage, which doesn't look right. So the question is, under what circumstances does an app need to use shared storage?

This question should be considered in two parts. First, which files should be stored in the shared storage? According to [Android Developer Documentation](https://developer.android.com/training/data-storage/shared), the shared storage stores media content and documents that users know and are easy to share. The offline map and offline dictionary files mentioned in the initial configuration can usually only be opened by the app that saves these files, so these files should be saved in the app-specific storage of the corresponding app instead of the shared storage.

The second part is which files in the shared storage are often read by the apps? There are mainly media files and user-selected files.

It is worth mentioning that storage redirect mainly restricts the app to use the path to access the file. Android provides a series of ways to access files using [Uri](https://developer.android.com/reference/android/net/Uri?hl=en), which are not affected by storage redirect.

## Optimization For Media Files

The Android system provides [Media Store](https://developer.android.com/reference/android/provider/MediaStore) to facilitate apps to quickly retrieve media files in the device. After you grant Cleaner sufficient permissions ([Install Zygisk module](https://github.com/MaterialCleaner/MaterialCleaner/wiki/Install-Zygisk-Module)), Cleaner can be aware of such behavior and show prompts when storage redirect prevents your app from interacting with the media store.