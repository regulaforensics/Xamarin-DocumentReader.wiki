## Android
After you complete scanning process, you will get `DocumentReaderResults` instance. Result contains different result types: text results, graphic results, JSON results and other. If you know exactly what type of text data you need to get (see [FieldType enum description](FieldType-description)), the fastest way to get the information from `DocumentReaderResults` instance is to use special functions:

```csharp
// Get full name
var name = results.GetTextFieldValueByType(EVisualFieldType.FtSurnameAndGivenNames);
// Get date of birth
var dateOfBirth = results.GetTextFieldValueByType(EVisualFieldType.FtDateOfBirth);
```

Also you can get images from graphic fields by the following way:
```csharp
// Get cropped portrait image
var portrait = results.GetGraphicFieldImageByType(EGraphicFieldType.GfPortrait);
// Get document front side image
var documentImage = results.GetGraphicFieldImageByType(EGraphicFieldType.GtDocumentFront);
```

You can go through all text fields, `DocumentReaderTextField` instances. `DocumentReaderTextField` instance contains different `DocumentReaderValue` instances from different sources (MRZ, OCR, Barcode, RFID). So to get values faster you can use `GetTextFieldValueByType` function:

```csharp
foreach (DocumentReaderTextField textField in results.TextResult.Fields)
{
    var value = results.GetTextFieldValueByType(textField.FieldType, textField.Lcid);
}
```

## iOS
After you completed scanning process you will get `DocumentReaderResults` instance. Result contains different result types: text results, graphic results, JSON results and other. If you know exactly what type of text data you will need to get (see [FieldType enum description](FieldType-description)), the fastest way to get the information from `DocumentReaderResults` instance is to use special functions:

```csharp
// Get full name
var name = result.GetTextFieldValueByTypeWithFieldType(FieldType.Surname_And_Given_Names);
// Get date of birth
var dateOfBirth = result.GetTextFieldValueByTypeWithFieldType(FieldType.Date_of_Birth);
// Get document number
var documentNumber = result.GetTextFieldValueByTypeWithFieldType(FieldType.Document_Number);
```

Also you can get images from graphic fields by the following way:

```csharp
// Get document front side image
documentImage.Image = result.GetGraphicFieldImageByTypeWithFieldType(GraphicFieldType.DocumentFront, ResultType.RawImage);
// Get cropped portrait image
portraitImageView.Image = result.GetGraphicFieldImageByTypeWithFieldType(GraphicFieldType.Portrait);
```

You can go through all text fields, `DocumentReaderTextField` instances. `DocumentReaderTextField` instance contains different `DocumentReaderValue` instances from different sources (MRZ, OCR, Barcode, RFID). So to get values faster you can use `GetTextFieldValueByTypeWithFieldType` function:

```csharp
foreach (var textField in result.TextResult.Fields)
{
    var value = result.GetTextFieldValueByTypeWithFieldType(textField.FieldType, textField.Lcid);
}
```