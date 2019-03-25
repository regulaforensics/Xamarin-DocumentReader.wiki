After [Initialization](Initialization) and [Scenario setup](Scenario-setup) are finished you can start document scanning process. During scanning process we return result in completion block from each camera shot with different current action (`DocReaderAction` enumeration):
* **complete** - scanning process was finished
* **process** - scanning process is not finished, you can get intermediate result from completion block
* **cancel** - scanning was cancelled by user

## Android
```csharp
public class MainActivity : DocumentReader.IDocumentReaderInitCompletion, DocumentReader.IDocumentReaderCompletion
{
    public void OnInitCompleted(bool success, string error)
    {
        if (success)
        {
            // starting video processing
            DocumentReader.Instance().ShowScanner(this);
        }
        else
        {
            // initialization was not successful
        }
    }

    public void OnCompleted(int action, DocumentReaderResults results, string error)
    {
        if (action == DocReaderAction.Complete)
        {
            Toast.MakeText(this, "Completed", ToastLength.Long).Show();
        }
        else
        {
            // something happened before all results were ready
            if (action == DocReaderAction.Cancel)
            {
                Toast.MakeText(this, "Scanning was cancelled", ToastLength.Long).Show();
            }
            else if (action == DocReaderAction.Error)
            {
                Toast.MakeText(this, "Error:" + error, ToastLength.Long).Show();
            }
        }
    }
}
```

## iOS
```csharp
public partial class ViewController : UIViewController
{
    DocReader docReader;

    // Use this code for recognize on photo from camera
    partial void UseCameraButtonTouch(UIButton sender)
    {
        //start recognize
        docReader.ShowScanner(this, ShowScannerCompleted);
    }

    void ShowScannerCompleted(DocReaderAction action, DocumentReaderResults result, NSString error)
    {
        switch (action)
        {
            case DocReaderAction.Cancel:
                Console.WriteLine("Cancelled by user");
                break;
            case DocReaderAction.Complete:
                Console.WriteLine("Completed");
                // through all available text fields
                foreach (var textField in result.TextResult.Fields)
                {
                    var value = result.GetTextFieldValueByTypeWithFieldType(textField.FieldType, textField.Lcid);
                    if (value != null)
                        Console.WriteLine("Field type name: {0}, value: {1}", textField.FieldName, value);
                }
                break;
            case DocReaderAction.Error:
                Console.WriteLine("Error string: " + error);
                break;
            case DocReaderAction.Process:
                Console.WriteLine("Scaning not finished. Result: " + result);
                break;
        }
    }
}
```