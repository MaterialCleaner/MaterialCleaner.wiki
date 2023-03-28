Record the file operations of apps. It provides a basis for writing the mounting rules and helps reduce the difficulty of using the app.

Android S and above users need to install [Media-Provider-Manager](https://github.com/MaterialCleaner/Media-Provider-Manager) and activate it using [LSPosed](https://github.com/LSPosed/LSPosed) to record file operations in app-specific storage.

It is worth noting that it's essential to configure the hide list! This is because the implementation of file system record has some "side effects": on systems without FUSE enabled, the Cleaner needs to inject processes, which may prevent some applications from running normally; on systems with FUSE enabled, the Cleaner will make apps to access Application-specific storage via FUSE, which will reduce the performance of file operations.

After the application is added to the hidden list, Cleaner will not record the file operations of the corresponding apps, and there will also be no "side effects".
