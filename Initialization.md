The **DocumentReader** initialization **works** fully **offline**. It simply use license file that you can get here: [licensing.regulaforensics.com](https://licensing.regulaforensics.com/). You should add this file to your project.

## Android
```csharp
public class MainActivity : DocumentReader.IDocumentReaderInitCompletion
{
    protected void initReader()
    {
        var bytes = default(byte[]);
        using (var streamReader = new StreamReader(Assets.Open("regula.license")))
        {
            using (var memstream = new MemoryStream())
            {
                streamReader.BaseStream.CopyTo(memstream);
                bytes = memstream.ToArray();
            }
        }

        DocumentReader.Instance().InitializeReader(this, bytes, this);
    }
 
    public void OnInitCompleted(bool success, string error)
    {
        if (success)
        {
            // initialization successful
        }
        else
        {
            // initialization was not successful
        }
    }
}
```

## iOS
```csharp
public partial class ViewController : UIViewController
{
    DocReader docReader;

    void InitializationReader()
    {
        // license initialization
        var licenseData = NSData.FromFile(NSBundle.MainBundle.PathForResource("regula.license", null));
        if (licenseData == null)
        {
            return;
        }
    }

    void DocReaderInitCompleted(bool successful, NSString error)
    {
        if (successfull)
        {
            // initialization successful
        }
        else
        {
            // initialization was not successful
        }
    }
}
```