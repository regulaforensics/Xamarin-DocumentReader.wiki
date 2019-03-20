## Android
If you want to read document from gallery, you should make sure that your app has permissions to read from external storage. You can check it using next code:
```csharp
//checking for image browsing permissions
if (ContextCompat.CheckSelfPermission(this, Manifest.Permission.ReadExternalStorage) != Permission.Granted)
{
    ActivityCompat.RequestPermissions(this, new string[] { Manifest.Permission.ReadExternalStorage }, PERMISSIONS_REQUEST_READ_EXTERNAL_STORAGE);
}
else
{
    //start image browsing
    CreateImageBrowsingRequest();
}
```

## iOS
Please note that as of **iOS 10**, access to the camera must be declared ahead of time or the app will crash. Because DocumentReader SDK requests access to the user's camera, usage of the Camera framework must be declared.

This is achieved easily by adding the `NSCameraUsageDescription` key to the `Info.plist` along with usage description string. This usage string is displayed when asking the user to allow access, so localization may be desired depending on your user base.