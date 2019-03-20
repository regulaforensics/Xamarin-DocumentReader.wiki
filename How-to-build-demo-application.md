You can find sources of demo application [here](https://github.com/regulaforensics/Xamarin-DocumentReader). 

## Preparation
* Download the [Visual Studio](https://visualstudio.microsoft.com/xamarin/).
* Check out the [requirements](https://github.com/regulaforensics/Xamarin-DocumentReader/wiki/Requirements).
* Download or clone the current repository using command  `git clone https://github.com/regulaforensics/Xamarin-DocumentReader.git`.
* Get trial license for demo application at [licensing.regulaforensics.com](https://licensing.regulaforensics.com/) (`regula.license`  file).
* Get database file (`db.dat` file)

## Android
1. Copy `regula.license` file to `DocumentReaderSample/Droid/Assets` folder.
2. Copy `db.dat` file to `DocumentReaderSample/Droid/Assets/Regula` forlder.
3. Launch _Visual Studio_ and select _File -> Open_ then select _DocumentReaderSample/DocumentReaderSample.sln_ file in file browser.
4. Download additional files proposed by _Visual Studio_ to build project (build tools, for example).
5. Change application ID (_Properties/AndroidManifest.xml_ file) to specified during registration of your license key at [licensing.regulaforensics.com](https://licensing.regulaforensics.com) (`com.regula.dr.fullrfid` by default).
6. Select appropriate build variant and run the application.

## iOS
1. Copy `regula.license` file to `DocumentReaderSample/iOS/Resources` folder.
2. Copy `db.dat` file to `DocumentReaderSample/iOS/Resources` folder.
3. Launch _Visual Studio_ and select _File -> Open_ then select _DocumentReaderSample/DocumentReaderSample.sln_ file in file browser.
4. Download additional files proposed by _Visual Studio_ to build project.
5. Change Bundle Identifier (_Info.plist_ file) to specified during registration of your license key at [licensing.regulaforensics.com](https://licensing.regulaforensics.com) (`com.regula.dr.full` by default).
6. Select appropriate build variant and run the application.