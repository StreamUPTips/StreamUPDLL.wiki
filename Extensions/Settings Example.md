# Settings Example 

## Full Example

You can use this as a Template

```cs
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using Streamer.bot.Plugin.Interface;
using StreamUP;

public class CPHInline
{

    // Initialise StreamUP Library
    public StreamUpLib SUP;
    public void Init()
    {
        SUP = new StreamUpLib(CPH, "sup000");
    }

    // Variable initialisation
    private string settingsMenuName = "StreamUP Settings | ProductName";
    public StreamUpLib.ProductInfo productInfo;
    public string actionName;
    public List<(string fontName, string fontFile, string fontUrl)> requiredFonts;

    public bool LoadProductInfo()
    {
        productInfo = new StreamUpLib.ProductInfo
        {
            ProductName = "ProductNameHere",
            ProductNumber = "sup000",
            ProductVersionNumber = new Version(0, 0, 0),
            RequiredLibraryVersion = new Version(2, 0, 0, 0),
            SceneName = "OBSSceneNameHere",
            SourceNameVersionCheck = "OBSSourceNameHere",
            SourceNameVersionNumber = new Version(1, 0, 0, 0),
            SettingsAction = "StreamerBotSettingsActionName",
        };

        CPH.SetGlobalVar($"{productInfo.ProductNumber}_ProductInfo", productInfo, false);
        return true;
    }
    
     public List<(string fontName, string fontFile, string fontUrl)> GetRequiredFonts()
    {
        requiredFonts = new List<(string fontName, string fontFile, string fontUrl)>
        {
            //("Digital-7 Mono", "digital-7 (mono).ttf", "https://www.dafont.com/digital-7.font")   
        };

        return requiredFonts;
    }

    public List<Control> AddSettingsToUI()
    {
        string tabName = "TabNameHere";

        List<string> listExample = new List<string>
        {
            "item1",
            "item2",
            "item3"
        };

        List<Control> settings =
        [
            SUP.AddActionDrop("Description", "DefaultValue", "SaveName", tabName),
            SUP.AddInt("Description", 500, int.MinValue, int.MaxValue, "SaveName", tabName),
            SUP.AddLabel("ThisIsALabel", tabName),
            SUP.AddLine(tabName),
            SUP.AddLink("LabelText", "InsertLinkHere", tabName),
            SUP.AddList("Description", listExample, "SaveName", tabName),
            SUP.AddMultiLineTextBox("Description", "DefaultValue", "SaveName", tabName),
            SUP.AddSpace(tabName),
            SUP.AddTextBox("DescriptionText","DefaultValue","SaveName", tabName),
            SUP.AddYesNo("Description", true, "SaveName", tabName),
        ];
        return settings;
    }

    public bool Execute()
    {
        // Load product info from above
        LoadProductInfo();

        // Set save file name
        CPH.SetArgument("saveFile", productInfo.ProductNumber);

        // Get current running actionName
        if (!CPH.TryGetArg("actionName", out actionName))
        {
            SUP.LogError("Unable to retrieve actionName args");
        }

        // Get and check required fonts
        GetRequiredFonts();
        SUP.CheckInstalledFonts(requiredFonts);

        // Load settings Menu
        CPH.Wait(600);
        List<Control> controls = AddSettingsToUI();
        Application.Run(SUP.BuildForm(settingsMenuName, controls, productInfo, 2));

        // Check settings have initialised correctly
        if (!SUP.InitialiseProduct(actionName, productInfo.ProductNumber, StreamUpLib.ProductType.Obs))
        {
            SUP.LogError("Product settings are not loaded correctly");
            return false;
        }

        return true;
    }
}
```

## Breakdown

### Required Usings

First you need to add the required usings.
    
```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using Streamer.bot.Plugin.Interface;
using StreamUP;
```
    
### Initialise StreamUpLib

Before we can use SUP Methods we need to initialise the SUP Libary.

```csharp
public StreamUpLib SUP;
public void Init()
    {
        SUP = new StreamUpLib(CPH, "sup000");
    }
```
    
### Set Some Initial Settings

We then add some pre-settings
    
```csharp
private string settingsMenuName = "StreamUP Settings | ProductName";
public ProductInfo productInfo;
public string actionName;
public List<(string fontName, string fontFile, string fontUrl)> requiredFonts;
```
    
### Load Product Info

Here we set our product info.

```csharp
public bool LoadProductInfo()
{
    productInfo = new ProductInfo
    {
        ProductName = "ProductNameHere",
        ProductNumber = "sup000",
        ProductVersionNumber = new Version(2, 0, 0, 0),
        RequiredLibraryVersion = new Version(2, 0, 0, 0),
        SceneName = "OBSSceneNameHere",
        SourceNameVersionCheck = "OBSSourceNameHere",
        SourceNameVersionNumber = new Version(1, 0, 0, 0),
        SettingsAction = "StreamerBotSettingsActionName",
    };

    CPH.SetGlobalVar($"{productInfo.ProductNumber}_ProductInfo", productInfo, false);
    return true;
}
```
    
### Check Fonts

This is where we check if any fonts are needed, if not needed you can leave this as is

```csharp
public List<(string fontName, string fontFile, string fontUrl)> GetRequiredFonts()
{
    requiredFonts = new List<(string fontName, string fontFile, string fontUrl)>
    {
        //("Digital-7 Mono", "digital-7 (mono).ttf", "https://www.dafont.com/digital-7.font")   
    };
    return requiredFonts;   
}
```
    
### Create Setting Elements

This is where you can create your elements you want, find out more about elements in the Settings Methods Section
    
```csharp
public List<Control> AddSettingsToUI()
    {
        string tabName = "TabNameHere";

        List<string> listExample = new List<string>
        {
            "item1",
            "item2",
            "item3"
        };

        List<Control> settings =
        [
            SUP.AddActionDrop("Description", "DefaultValue", "SaveName", tabName),
            SUP.AddInt("Description", 500, int.MinValue, int.MaxValue, "SaveName", tabName),
            SUP.AddLabel("ThisIsALabel", tabName),
            SUP.AddLine(tabName),
            SUP.AddLink("LabelText", "InsertLinkHere", tabName),
            SUP.AddList("Description", listExample, "SaveName", tabName),
            SUP.AddMultiLineTextBox("Description", "DefaultValue", "SaveName", tabName),
            SUP.AddSpace(tabName),
            SUP.AddTextBox("DescriptionText","DefaultValue","SaveName", tabName),
            SUP.AddYesNo("Description", true, "SaveName", tabName),
        ];
        return settings;
    }
```
    
### Main Execute
    
This is the main execute

```csharp
public bool Execute()
{
    // Load product info from above
    LoadProductInfo();

    // Set save file name - This is needed to tell where to load or save the data
    CPH.SetArgument("saveFile", productInfo.ProductNumber);

    // Get current running actionName
    if (!CPH.TryGetArg("actionName", out actionName))
    {
        SUP.LogError("Unable to retrieve actionName args");
    }

    // Get and check required fonts
    GetRequiredFonts();
    SUP.CheckInstalledFonts(requiredFonts);

    // Load settings Menu
    CPH.Wait(600);
    List<Control> controls = AddSettingsToUI();
    Application.Run(SUP.BuildForm(settingsMenuName, controls, productInfo, 2));

    // Check settings have initialised correctly
    if (!SUP.InitialiseProduct(actionName, productInfo.ProductNumber, StreamUpLib.ProductType.Obs))
    {
        SUP.LogError("Product settings are not loaded correctly");
        return false;
    }
    SUP.SettingsDispose(); // This tells the code we are done with the settings data for now
    return true;
}
```
