**Scenario** is the **main setting** for DocumentReader SDK. It controls all scanning process of Core framework. Depending on the selected scenario Core can work in different ways. You can get all available scenarios **after initialization** in code:

## Android
```csharp
//getting current processing scenario and loading available scenarios to ListView
var currentScenario = DocumentReader.Instance().ProcessParams.Scenario;
var scenarios = new List<String>();
foreach (DocumentReaderScenario scenario in DocumentReader.Instance().AvailableScenarios)
{
    scenarios.Add(scenario.Name);
}
```

`DocumentReaderScenario` class contains two main properties:
* **name** - name of a scenario, you should use it to set a scenario for DocumentReader SDK.
* **description** - description of the scenario that describes how a scenario can be used.

## iOS
```csharp
//Get available scenarios
foreach (var scenarion in docReader.AvailableScenarios)
{
    Console.WriteLine(scenarion);
}
```

`Scenario` class contains two main properties:
* **identifier** - string identifier, you should use it to set a scenario for DocumentReader SDK.
* **scenarioDescription** - description of the scenario that describes how a scenario can be used.