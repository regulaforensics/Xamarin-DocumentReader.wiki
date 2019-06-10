# Content
* [Android](#android)
  * [Process Params](#process-params)
    * [Multipage Processing](#multipage-processing)
    * [Date Format](#date-format)
    * [Logs](#logs)
    * [Scenario](#scenario)
    * [Barcode Types](#barcode-types)
    * [RFID-chip](#rfid-chip)
    * [Filters](#filters)
    * [Detection](#detection)
  * [Functionality](#functionality)
    * [Camera Frame](#camera-frame)
    * [Buttons](#buttons)
    * [Detection](#detection-1)
    * [Orientation](#orientation)
    * [Single Frame Capturing](#single-frame-capturing)
  * [Customization](#customization)
    * [Camera Frame](#camera-frame-1)
    * [Status Message](#status-message)
    * [Result Status Message](#result-status-message)
    * [Animation](#animation)
    * [Visual Elements](#visual-elements)
    * [Skip Button](#skip-button)
    * [Loading Indicator](#loading-indicator)
    * [Background](#background)
  * [Version](#version)
* [iOS](#ios)
  * [Process Params](#process-params-1)
    * [Multipage Processing](#multipage-processing-1)
    * [Date Format](#date-format-1)
    * [Logs](#logs-1)
    * [Scenario](#scenario-1)
    * [Barcode Types](#barcode-types-1)
    * [Filters](#filters-1)
    * [Detection](#detection-2)
  * [Functionality](#functionality-1)
    * [Camera Frame](#camera-frame-2)
    * [Buttons](#buttons-1)
    * [Detection](#detection-3)
    * [Orientation](#orientation-1)
    * [Video Settings](#video-settings)
    * [Single Result](#single-result)
    * [Back or Front camera](#back-or-front-camera)
  * [Customization](#customization-1)
    * [Camera Frame](#camera-frame-3)
    * [Status Message](#status-message-1)
    * [Result Status Message](#result-status-message-1)
    * [Animation](#animation-1)
    * [Visual Elements](#visual-elements-1)
    * [Skip Button](#skip-button-1)
    * [Loading Indicator](#loading-indicator-1)
    * [Background](#background-1)
  * [Version](#version-1)
  * [Other](#other)
    * [Camera Session](#camera-session)


# Android
## Process Params
### Multipage Processing

Multipage processing allows to read more than one page. Turn on/off multipage:
```csharp
DocumentReader.Instance().ProcessParams.MultipageProcessing = true/false
```

### Date Format

You can change the format string of displayed dates in the results. Mask examples: "dd/mm/yyyy", "mm/dd/yyyy", "dd-mm-yyyy", "mm-dd-yyyy", "dd/mm/yy":
```csharp
DocumentReader.Instance().ProcessParams.DateFormat = "dd-mm-yyyy"
```

### Logs
If set, CORE logs will be written to logcat:
```csharp
DocumentReader.Instance().ProcessParams.Logs = true/false
```

If set, input images will be saved (in case of reading problems). Turn on/off images saving:
```csharp
DocumentReader.Instance().ProcessParams.DebugSaveImages = true/false
```

If set, deep logs will be saved (in case of reading problems). Turn on/off logs saving:
```csharp
DocumentReader.Instance().ProcessParams.DebugSaveLogs = true/false
```

If set, input images will be cropped and saved. Turn on/off image saving:
```csharp
DocumentReader.Instance().ProcessParams.DebugSaveCroppedImages = true/false
```

Allows you to get the path to the folder of the current session. Before using this, enable save logs. Each new session provides different path:
```csharp
DocumentReader.Instance().ProcessParams.SessionLogFolder
```

### Scenario

Set proper scenario. You can find information of how to get available scenarios [here](Available-Scenarios):
```csharp
DocumentReader.Instance().ProcessParams.Scenario = "Barcode"
```
### Barcode Types
Set the types of [barcodes](BarcodeType-description) that you wish to process:
```csharp
DocumentReader.Instance().ProcessParams.DoBarcodes = new String[] { BarcodeTypes.Qr, BarcodeTypes.Barcode1D }
```

### RFID-chip
RFID-chip reading parametrs:
```csharp
DocumentReader.Instance().ProcessParams.RfidScenario
```

### Filters
Set the [list of the document ID's](https://downloads.regulaforensics.com/work/SDK/doc/AllDocs/Documents%20List.xls) to process. All documents will be processed, if empty:
```csharp
DocumentReader.Instance().ProcessParams.DocumentIDList = new int[] { -274257313, -2004898043 }
```

If you read document which contains MRZ, all fields will be extracted. If you read document with OCR, you can set the list of [field types](FieldType-description) that you wish to extract, other fields will be skipped during processing.  All fields will be extracted, if the _fieldTypesFilter_ is empty:
```csharp
DDocumentReader.Instance().ProcessParams.FieldTypesFilter = new int[] { EVisualFieldType.FtDateOfExpiry}
```

### Detection
If you enable this parameter, document focus check will be omitted:
```csharp
DocumentReader.Instance().ProcessParams.DisableFocusingCheck = true/false
```

## Functionality
### Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_1_nexus5x-portrait.png)

Set this setting to override default cropping frame on camera activity provided by scenario using one of [**DocReaderFrame**](DocReaderFrame-description) members:
```csharp
DocumentReader.Instance().Functionality.CameraFrame = DocReaderFrame.Max
```

Frame is cropped by camera frame. If you set the camera frame to full screen, CORE will crop frame by phone borders. Using this setting may lead to lower performance because of huge frame size. Any changes which are connected with camera frame alter scanning process. You can also set the [camera frame width](#camera-frame-1).

### Buttons

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_9_nexus5x-portrait.png)

Show/hide torch button:
```csharp
DocumentReader.Instance().Functionality.ShowTorchButton = true/false
```

You can close camera view manually by using `DocumentReader.Instance().stopScanner()` function. Show/hide close button:
```csharp
DocumentReader.Instance().Functionality.ShowCloseButton = true/false
```

_Capture_ allows to take picture and process as a single frame. Show/hide _capture_ button:
```csharp
DocumentReader.Instance().Functionality.ShowCaptureButton = true/false
```

If set, frame expanding button will be shown on video capture screen. Show/hide change frame button:
```csharp
DocumentReader.Instance().Functionality.ShowChangeFrameButton = true/false
```

Show/hide skip next page button:
```csharp
DocumentReader.Instance().Functionality.ShowSkipNextPageButton = true/false
```

Show/hide the button for switching between cameras during processing:
```csharp
DocumentReader.Instance().Functionality.ShowCameraSwitchBtn = true/false
```

### Detection

DocumentReader will receive data from Motion Sensor and pause scanning when device is moving. Turn on/off video capture motion control:
```csharp
DocumentReader.Instance().Functionality.VideoCaptureMotionControl = true/false
```

If set, scanning will be paused while camera is focusing (it can decrease camera processing speed):
```csharp
DocumentReader.Instance().Functionality.SkipFocusingFrames = true/false
```

### Orientation

Defines orientation of activities by using one of [`DocReaderOrientation`](DocReaderOrientation-description) members:
```csharp
DocumentReader.Instance().Functionality.Orientation = DocReaderOrientation.Portrait
```

### Single Frame Capturing

If set, as soon as document is located during video mode, picture will be taken and processed as single frame. It is used for devices with poor-quality video preview:
```csharp
DocumentReader.Instance().Functionality.PictureOnBoundsReady = true/false
```

## Customization
### Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_1_nexus5x-portrait.png)
Set thickness of document bounds border on the video preview (dp):
```csharp
DocumentReader.Instance().Customization.CameraFrameBorderWidth
```

Hex string of document bounds border color in default state:
```csharp
DocumentReader.Instance().Customization.CameraFrameDefaultColor
```

Hex string of document bounds border color in document detected state:
```csharp
DocumentReader.Instance().Customization.CameraFrameActiveColor
```

Defines the shape of document bounds border. Use one of [`FrameShapeType`](CameraFrameShapeType-description) members:
```csharp
DocumentReader.Instance().Customization.CameraFrameShapeType = FrameShapeType.Corner
```

Defines the length (dp) of the corner side in shape mode `FrameShapeType.Corner`:
```csharp
DocumentReader.Instance().Customization.CameraFrameLineLength
```
Frame is cropped by camera frame. Any changes with camera frame may alter scanning process. You can change the default camera frame view, even remove it. Discover [Functionality](#camera-frame) page to find out how to do it.

### Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_2_nexus5x-portrait.png)

Set a status message next to the frame:
```csharp
DocumentReader.Instance().Customization.Status
```

Turn on/off status message:
```csharp
DocumentReader.Instance().Customization.ShowStatusMessages = true/false
```

Set the text font for the status message, so-called hint message:
```csharp
DocumentReader.Instance().Customization.StatusTextFont
```

Size of main text status (sp):
```csharp
DocumentReader.Instance().Customization.StatusTextSize
```

Hex string of main text status color:
```csharp
DocumentReader.Instance().Customization.StatusTextColor
```

Allows you to change the location of the status. For example, if you set the multiplier to 0.5 and the number of pixels by vertical is equal to 800, your message will be centralized and located at 200 px from top, i.e. (800 / 2) * 0.5 = 200 px. If multiplier is equal to 1, the message will be centered. If multiplier is equal to zero, default location will be used:
```csharp
DocumentReader.Instance().Customization.StatusPositionMultiplier = 0.5D
```

### Result Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_4_nexus5x-portrait.png)

Turn on/off result status message:
```csharp
DocumentReader.Instance().Customization.ShowResultStatusMessages = true/false
```

Set the text font for the current status:
```csharp
DocumentReader.Instance().Customization.ResultStatusTextFont
```

Set the size of current text status (sp):
```csharp
DocumentReader.Instance().Customization.ResultStatusTextSize
```

Hex string of current text status color:
```csharp
DocumentReader.Instance().Customization.ResultStatusTextColor
```

Hex string of current text status background color:
```csharp
DocumentReader.Instance().Customization.ResultStatusBackgroundColor
```

Allows you to change the location of the results status. For example, if you set the multiplier to 0.5 and the number of pixels by vertical is equal to 800, your message will be centralized and located at 200 px from top, i.e. (800 / 2) * 0.5 = 200 px. If multiplier is equal to 1, the message will be centered. If multiplier is equal to zero, default location will be used:
```csharp
DocumentReader.Instance().Customization.ResultStatusPositionMultiplier = 0.5D
```

### Animation

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_5_nexus5x-portrait.png)

If set, animation showing how to position document will be displayed. Show/hide help animation:
```csharp
DocumentReader.Instance().Customization.ShowHelpAnimation = true/false
```

If set, expecting page turn animation will be shown. Turn on/off next page animation:
```csharp
DocumentReader.Instance().Customization.ShowNextPageAnimation = true/false
```

You can set image for help animation. If not set, default image will be used:
```csharp
DocumentReader.Instance().Customization.HelpAnimationImageID = Resource.Drawable.icon
```

You can set front image for multipage animation. If not set, default image will be used:
```csharp
DocumentReader.Instance().Customization.MultipageAnimationFrontImage = Resource.Drawable.icon
```

You can set back image for multipage animation. If not set, default image will be used:
```csharp
DocumentReader.Instance().Customization.MultipageAnimationBackImage = Resource.Drawable.icon
```

### Visual Elements

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_6_nexus5x-portrait.png)

Hex string of visual elements color (one for all):
```csharp
DocumentReader.Instance().Customization.TintColor
```

### Skip Button
![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot%20_10_nexus5x-portrait.png)
Set the background color to the multipage button:
```csharp
DocumentReader.Instance().Customization.MultipageButtonBackgroundColor
```

### Loading Indicator

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_7_nexus5x-portrait.png)

Hex string of loading indicator(s) color. You can see it if you press the capture button:
```csharp
DocumentReader.Instance().Customization.ActivityIndicatorColor
```

### Background

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_8_nexus5x-portrait.png)

If set, background will be darkened around the document detection frame. Show/hide background mask:
```csharp
DocumentReader.Instance().Customization.ShowBackgroundMask = true/false
```

Allows to set image within [camera frame](#camera-frame-1):
```csharp
DocumentReader.Instance().Customization.BorderBackgroundImage = Resource.Drawable.icon
```

## Version
To get the API version use:
```csharp
DocumentReader.Instance().Version.Api
```

To get the CORE version use:
```csharp
DocumentReader.Instance().Version.Core
```

To get the CORE mode use:
```csharp
DocumentReader.Instance().Version.CoreMode
```

Allows you to get database id, e.g. KAZ:
```csharp
DocumentReader.Instance().Version.Database.DatabaseID
```

To get the database version use:
```csharp
DocumentReader.Instance().Version.Database.Version
```

Allows you to get the database export date:
```csharp
DocumentReader.Instance().Version.Database.Date
```

To get the list of supported database documents use:
```csharp
DocumentReader.Instance().Version.Database.DatabaseDescription
```

Allows to get the number of supported database countries:
```csharp
DocumentReader.Instance().Version.Database.CountriesNumber
```

Allows to get the number of supported database documents:
```csharp
DocumentReader.Instance().Version.Database.DocumentsNumber
```

# iOS
## Process Params
### Multipage Processing

Multipage processing allows to read more than one page. Turn on/off multipage:
```csharp
docReaderInstance.ProcessParams.MultipageProcessing = true/false
```

### Date Format

You can change the format string of displayed dates in the results. Mask examples: "dd/mm/yyyy", "mm/dd/yyyy", "dd-mm-yyyy", "mm-dd-yyyy", "dd/mm/yy":
```csharp
docReaderInstance.ProcessParams.DateFormat = "dd-mm-yyyy"
```

### Logs

If set, CORE logs will be written to the console:
```csharp
docReaderInstance.ProcessParams.Logs = true/false
```

If set, input images will be saved (in case of reading problems). Turn on/off images saving:
```csharp
docReaderInstance.ProcessParams.DebugSaveImages = true/false
```

If set, input images will be cropped and saved. Turn on/off image saving:
```csharp
docReaderInstance.ProcessParams.DebugSaveCroppedImages = true/false
```

If set, deep logs will be saved (in case of reading problems). Turn on/off logs saving:
```csharp
docReaderInstance.ProcessParams.DebugSaveLogs = true/false
```

Allows you to get the path to the folder of the current session. Before using this, enable save logs. Each new session provides different path:
```csharp
docReaderInstance.ProcessParams.SessionLogFolder
```

### Scenario

Set proper scenario. You can find information of how to get available scenarios [here](Available-Scenarios):
```csharp
docReaderInstance.ProcessParams.Scenario = "Barcode"
```

### Barcode Types
Set the types of [barcodes](BarcodeType-description) that you wish to process:
```csharp
docReaderInstance.ProcessParams.BarcodeTypes = new NSNumber[] { (int)BarcodeType.Aztec, (int)BarcodeType.Qr }
```

### Filters
Set the [list of the document ID's](https://downloads.regulaforensics.com/work/SDK/doc/AllDocs/Documents%20List.xls) to process. All documents will be processed, if empty:
```csharp
docReaderInstance.ProcessParams.DocumentIDList = new NSNumber[] { -274257313, -2004898043 }
```

If you read document which contains MRZ, all fields will be extracted. If you read document with OCR, you can set the list of [field types](FieldType-description) that you wish to extract, other fields will be skipped during processing.  All fields will be extracted, if the _fieldTypesFilter_ is empty:
```csharp
docReaderInstance.ProcessParams.FieldTypesFilter = new NSNumber[] { (int)FieldType.Date_of_Expiry }
```

### Detection
If you enable this parameter, document focus check will be omitted:
```csharp
docReaderInstance.ProcessParams.DisableFocusingCheck = true/false
```

## Functionality
### Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_1_iphone8spacegrey_portrait.png)

Set this setting to override default cropping frame on camera activity provided by scenario using one of [**DocReaderFrame**](DocReaderFrame-description) members:
```csharp
docReaderInstance.Functionality.CameraFrame = DocReaderFrame.Max
```
Frame is cropped by camera frame. If you set the camera frame to full screen, CORE will crop frame by phone borders. Using this setting may lead to lower performance because of huge frame size. Any changes which are connected with camera frame alter scanning process. You can also set the [camera frame width](#camera-frame-3).

### Buttons

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_10_iphone8spacegrey_portrait.png)

Show/hide torch button:
```csharp
docReaderInstance.Functionality.ShowTorchButton = true/false
```

You can close camera view manually by using `docReaderInstance.StopScanner()` function. Show/hide close button:
```csharp
docReaderInstance.Functionality.ShowCloseButton = true/false
```

_Capture_ allows to take picture and process it as single frame. Show/hide _capture_ button:
```csharp
docReaderInstance.Functionality.ShowCaptureButton = true/false
```

If set, frame expanding button will be shown on video capture screen. Show/hide change frame button:
```csharp
docReaderInstance.Functionality.ShowChangeFrameButton = true/false
```

Show/hide skip next page button:
```csharp
docReaderInstance.Functionality.ShowSkipNextPageButton = true/false
```

Show/hide the button for switching between cameras during processing:
```csharp
docReaderInstance.Functionality.ShowCameraSwitchBtn = true/false
```


### Detection

DocumentReader will receive data from Motion Sensor and pause scanning when device is moving. Turn on/off video capture motion control:
```csharp
docReaderInstance.Functionality.VideoCaptureMotionControl = true/false
```

If set, scanning will be paused while camera is focusing (it can decrease camera processing speed):
```csharp
docReaderInstance.Functionality.SkipFocusingFrames = true/false
```

### Orientation

Defines orientation of activities by using one of [`DocReaderOrientation`](DocReaderOrientation-description) members:
```csharp
docReaderInstance.Functionality.Orientation = DocReaderOrientation.Portrait
```

**Note**: Make sure that selected orientation corresponds to your application’s orientation. Otherwise, it may lead to unexpected behaviour.

### Video settings
Set the frame resolution. Use on of [`AVCaptureSession`](https://developer.xamarin.com/api/type/MonoMac.AVFoundation.AVCaptureSession/#Public_Properties) members:
```csharp
docReaderInstance.Functionality.VideoSessionPreset = AVFoundation.AVCaptureSession.Preset1920x1080
```

### Single Result
If set, the result will be displayed as soon as it is received:
```csharp
docReaderInstance.Functionality.SingleResult = true/false
```

### Back or Front camera
You can set [`AVCaptureDevicePosition`](https://developer.xamarin.com/api/type/MonoMac.AVFoundation.AVCaptureDevicePosition/) for video session:
```csharp
docReaderInstance.Functionality.CameraPosition = AVFoundation.AVCaptureDevicePosition.Back
```

## Customization
### Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_1_iphone8spacegrey_portrait.png)

Set thickness of document bounds border on the video preview (dp):
```csharp
docReaderInstance.Customization.CameraFrameBorderWidt
```

Hex string of document bounds border color in default state:
```csharp
docReaderInstance.Customization.CameraFrameDefaultColor
```

Hex string of document bounds border color in document detected state:
```csharp
docReaderInstance.Customization.CameraFrameActiveColor
```

Defines the shape of document bounds border. Use one of [`CameraFrameShapeType`](CameraFrameShapeType-description) members:
```csharp
docReaderInstance.Customization.CameraFrameShapeType = CameraFrameShapeType.Corners
```

Defines the length (dp) of the corner side in shape mode **CameraFrameShapeType.Corners**:
```csharp
docReaderInstance.Customization.CameraFrameLineLength
```
Frame is cropped by camera frame. Any changes with camera frame may alter scanning process. You can change the default camera frame view, even remove it. Discover [Functionality](#camera-frame-2) page to find out how to do it.

### Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_2_iphone8spacegrey_portrait.png)

Set a status message next to the frame:
```csharp
docReaderInstance.Customization.Status
```

Turn on/off status message:
```csharp
docReaderInstance.Customization.ShowStatusMessages = true/false
```

Set the text font for the status message, so-called hint message:
```csharp
docReaderInstance.Customization.StatusTextFont
```

Hex string of main text status color:
```csharp
docReaderInstance.Customization.StatusTextColor
```

Allows you to change the location of the status. For example, if you set the multiplier to 0.5 and the number of pixels by vertical is equal to 800, your message will be centralized and located at 200 px from top, i.e. (800 / 2) * 0.5 = 200 px. If multiplier is equal to 1, the message will be centered. If multiplier is equal to zero, default location will be used:
```csharp
docReaderInstance.Customization.StatusPositionMultiplier = 0.5
```

### Result Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_4_iphone8spacegrey_portrait.png)

Turn on/off result status message:
```csharp
docReaderInstance.Customization.ShowResultStatusMessages = true/false
```

Set the text font for the current status:
```csharp
docReaderInstance.Customization.ResultStatusTextFont
```

Hex string of current text status color:
```csharp
docReaderInstance.Customization.ResultStatusTextColor
```

Hex string of current text status background color:
```csharp
docReaderInstance.Customization.ResultStatusBackgroundColor
```

Allows you to change the location of the results status. For example, if you set the multiplier to 0.5 and the number of pixels by vertical is equal to 800, your message will be centralized and located at 200 px from top, i.e. (800 / 2) * 0.5 = 200 px. If multiplier is equal to 1, the message will be centered. If multiplier is equal to zero, default location will be used:
```csharp
docReaderInstance.Customization.ResultStatusPositionMultiplier = 0.5
```

### Animation

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_5_iphone8spacegrey_portrait.png)

If set, animation showing how to position document will be displayed. Show/hide help animation:
```csharp
docReaderInstance.Customization.ShowHelpAnimation = true/false
```

If set, expecting page turn animation will be shown. Turn on/off next page animation]:
```csharp
docReaderInstance.Customization.ShowNextPageAnimation = true/false
```

You can set image for help animation. If not set, default image will be used:
```csharp
docReaderInstance.Customization.HelpAnimationImage = UIImage.FromBundle("icon.png")
```

You can set front image for multipage animation. If not set, default image will be used:
```csharp
docReaderInstance.Customization.MultipageAnimationFrontImage = UIImage.FromBundle("icon.png")
```

You can set back image for multipage animation. If not set, default image will be used:
```csharp
docReaderInstance.Customization.MultipageAnimationBackImage = UIImage.FromBundle("icon.png")
```

### Visual Elements

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_6_iphone8spacegrey_portrait.png)

Hex string of visual elements color (one for all):
```csharp
docReaderInstance.Customization.TintColor
```

### Skip Button

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_9_iphone8spacegrey_portrait.png)

Hex string of page skipping button background:
```csharp
docReaderInstance.Customization.MultipageButtonBackgroundColor
```

### Loading Indicator

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_7_iphone8spacegrey_portrait.png)

Hex string of loading indicator(s) color. You can see it if you press the capture button:
```csharp
docReaderInstance.Customization.ActivityIndicatorColor
```

### Background

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_8_iphone8spacegrey_portrait.png)

If set, background will be darkened around the document detection frame. Show/hide background mask:
```csharp
docReaderInstance.Customization.ShowBackgroundMask = true/false
```

Allows to set image within [camera frame](Customization#camera-frame):
```csharp
docReaderInstance.Customization.BorderBackgroundImage = UIImage.FromBundle("icon.png")
```

## Version
To get the API version use:
```csharp
docReaderInstance.Version.Api
```

To get the CORE version use:
```csharp
docReaderInstance.Version.Core
```

To get the CORE mode use:
```csharp
docReaderInstance.Version.CoreMode
```


Allows you to get database id, e.g. KAZ:
```csharp
docReaderInstance.Version.Database.DatabaseID
```

To get the database version use:
```csharp
docReaderInstance.Version.Database.Version
```

Allows you to get the database export date:
```csharp
docReaderInstance.Version.Database.Date
```

To get the list of supported database documents use:
```csharp
docReaderInstance.Version.Database.DatabaseDescription
```

Allows to get the number of supported database countries:
```csharp
docReaderInstance.Version.Database.CountriesNumber
```

Allows to get the number of supported database documents:
```csharp
docReaderInstance.Version.Database.DocumentsNumber
```

## Other
### Camera Session
If set, camera session will be paused as soon as the result is received:
```csharp
docReaderInstance.CameraSessionIsPaused = true/false
```