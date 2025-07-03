## Headings And Misc

```csharp
    Control AddHeading(string headingText, string tabName = "General"); //Generic Heading
    Control AddLabel(string labelText, string tabName = "General"); //Generic Label
    Control AddInfo(string labelText, string tabName = "General"); //Label that doesnt Alt BG
    Control AddLink(string labelText, string url, string tabName = "General"); // Adds a Link
    Control AddLine(string tabName = "General"); //Generic Line
    Control AddDescription(string labelText, string tabName = "General"); //A Label but italics
    Control AddSpace(string tabName = "General"); //Generic Space (Will not Alt BG)
    Control AddEnd(string tabName = "General");//Space that will Alt BG
```
    
Text Based
    
```csharp
    Control AddTextBox(string description, string defaultValue, string saveName, strintabName = "General");
    Control AddMultiLineTextBox(string description, string defaultValue, string saveName, string tabName = "General");
    Control AddLimitText(string description, string defaultValue, int textLimit, string saveName, string tabName = "General");
    Control AddList(string description, List<string> defaultValue, string saveName, string tabName = "General");
    Control AddPassword(string description, string saveName, string tabName = "General");
    Control AddDropDown(string description, string[] dropdown, string defaultValue, string saveName, string tabName = "General");
    Control AddStringDictionary(string description, string columnOneName, string columnTwoName, Dictionary<string, string> defaultValue, string saveName, string tabName = "General");
    ```
    

Numbers
    
    ```csharp
    Control AddInt(string description, int defaultValue, int min, int max, string saveName, string tabName = "General");
    Control AddDecimal(string description, double defaultValue, int decimalPlaces, double increments, string saveName, string tabName = "General");
    Control AddTrackbar(string description, int defaultValue, int min, int max, string saveName, string tabName = "General");
    Control AddIntDictionary(string description, string columnOneName, string columnTwoName, Dictionary<string, int> defaultValue, string saveName, string tabName = "General");
    ```
    
Bools
    
    ```csharp
    Control AddTrueFalse(string description, bool defaultValue, string saveName, string tabName = "General");
    Control AddYesNo(string description, bool defaultValue, string saveName, string tabName = "General");
    Control AddOnOff(string description, bool defaultValue, string saveName, string tabName = "General");
    Control AddCustomBool(string description, bool defaultValue, string trueName, string trueColor, string falseName, string falseColor, string saveName, string tabName = "General");
    Control AddChecklist(string description, Dictionary<string, bool> checkListItems, string saveName, string tabName = "General");
    ```
    
Colours
    
    ```csharp
    Control AddColour(string description, string defaultValue, string saveName, string tabName = "General");
    Control AddColor(string description, string defaultValue, string saveName, string tabName = "General");
    ```
    
File and Folders
    
    ```csharp
    Control AddFile(string description, string saveName, string tabName = "General");
    Control AddFolder(string description, string saveName, string tabName = "General");
    ```
    
Fonts
    
    ```csharp
    Control AddFont(string description, string defaultName, string defaultSize, string defaultStyle, stringaveName, string tabName = "General");
    ```
    
Streamerbot
    
    ```csharp
    Control AddRunAction(string description, string buttonText, string actionName, bool runImmediately, string tabName = "General");
    Control AddRunMethod(string description, string buttonText, string executeCode, string methodName, string tabName = "General");
    Control AddActionDrop(string description, string defaultValue, string saveName, string tabName = "General");
    Control AddRewardDrop(string description, string defaultValue, string saveName, string tabName = "General");
    Control AddGroupsDrop(string description, string defaultValue, string saveName, string tabName = "General");
    ```