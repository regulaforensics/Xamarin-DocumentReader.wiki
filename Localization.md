Regula SDK supports localization. If any language required by your application is not supported by Regula SDK or you want to change our localized string, you can add localized strings to resource files and allow the Regula SDK to be presented to the users in their desired system locale.
## Android
To do this, simply add the needed strings to `Strings.xml` file. All identifiers are available in provided framework.

**Note**: Official Microsoft documentation are available [here](https://docs.microsoft.com/en-us/xamarin/android/app-fundamentals/localization).

## iOS
To get started, include the string resource file named `RegulaSDK.strings` provided with the latest Regula release version to your project's Resources folder. This file name is required and customization will only work if set as specified. Next, navigate to `Project Settings → Source` and in the `Localizations` section add your desired language, making sure to include `RegulaSDK.strings` as a Resource File. Now you can redefine every string in Regula SDK with the appropriate translated values. This way, when the user has their device's System Language set to a language supported by your application, Regula SDK will utilize the appropriate string resources.

**Note**: For more information on localizing your application and best practices, please see the official Microsoft [documentation](https://docs.microsoft.com/en-us/xamarin/ios/app-fundamentals/localization/).