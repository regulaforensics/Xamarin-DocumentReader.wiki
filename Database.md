Database stores the documents' data. It's mandatory to have `db.dat` file if type of the document, OCR zone information should be recognized. If MRZ, Barcode recognition or image cropping are used, there is no need to have the `db.dat` file.

**Note**: After db.dat is added, it'll be unpacked and a few new files will be created.

The options to get the `db.dat` file are presented below.

## Android
### Prepare database
For reduce your package size database (`db.dat` file) can be obtained from the network. In order to donwload `db.dat` file you should know its identifier, all database identifiers you can find on https://licensing.regulaforensics.com.
```csharp
public class MainActivity : DocumentReader.IDocumentReaderCompletion
{
    protected override void OnCreate(Bundle bundle)
    {
        DocumentReader.Instance().PrepareDatabase(this, "Full", this);
    }
 
    public void OnPrepareCompleted(bool status, String error1)
    {
        //database downloaded
    }

    public void OnPrepareProgressChanged(int progress)
    {
        //get progress update
    }
}
```
When operation is completed successfully, `db.dat` file will get to resources in the same way as if you add it manually. This operation should be run before initialization process.

### Update database
For getting always the latest version of database you can run autoupdate function:
```csharp
public class MainActivity : DocumentReader.IDocumentReaderCompletion
{
    protected override void OnCreate(Bundle bundle)
    {
        DocumentReader.Instance().RunAutoUpdate(this, "Full", this);
    }
 
    public void OnPrepareCompleted(bool status, String error1)
    {
        //database downloaded
    }

    public void OnPrepareProgressChanged(int progress)
    {
        //get progress update
    }
}
```
When operation is completed successfully, `db.dat` file will get to resources after update and will be used in next initialization.

### Add database manually
You can manually add database to the project. First of all, follow the next link [licensing.regulaforensics.com](https://licensing.regulaforensics.com/), select page "Databases" and download `db.dat` file. After this you need to create `Assets` and `Regula` folders in your project and add `db.dat` file to `Droid/Assets/Regula` folder.

## iOS
### Prepare database
For reduce your package size database (`db.dat` file) can be obtained from the network. In order to donwload `db.dat` file you should know its identifier, all database identifiers you can find on https://licensing.regulaforensics.com.
```csharp
docReader.PrepareDatabaseWithDatabaseID("Full",
    (progress) => { 
        //get progress update
    }, (success, error) => {
    if(success)
    {
        //database downloaded
    }
})
```
When operation is completed successfully, `db.dat` file will get to resources in the same way as if you add it manually. This operation should be run before initialization process.

### Update database
For getting always the latest version of database you can run autoupdate function:
```csharp
docReader.RunAutoUpdateWithDatabaseID("Full",
    (progress) => { 
        //get progress update
    }, (success, error) => {
    if(success)
    {
        //database downloaded
    }
})
```
When operation is completed successfully, `db.dat` file will get to resources after update and will be used in next initialization.

### Add database manually
You can manually add database (`db.dat` file) to the project. First of all, follow the next link [licensing.regulaforensics.com](https://licensing.regulaforensics.com/), select page "Databases" and download `db.dat` file. After this you need to create `Resources` folder in your project and add `db.dat` file to `iOS/Resources ` folder.