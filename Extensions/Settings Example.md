# Settings Example 

## Full Example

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

Required Usings
    
   ```csharp
    using System;
    using System.Collections.Generic;
    using System.Windows.Forms;
    using Streamer.bot.Plugin.Interface;
    using StreamUP;
    ```
    
Initialise StreamUpLib
    
    ```csharp
      public StreamUpLib SUP;
        public void Init()
        {
            SUP = new StreamUpLib(CPH, "sup000");
        }
    ```
    
Set Some Initial Settings
    
    ```csharp
      private string settingsMenuName = "StreamUP Settings | ProductName";
      public StreamUpLib.ProductInfo productInfo;
      public string actionName;
      public List<(string fontName, string fontFile, string fontUrl)> requiredFonts;
    ```
    
Load Product Info
    
    ```csharp
      public bool LoadProductInfo()
        {
            productInfo = new StreamUpLib.ProductInfo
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
    
Check Fonts
    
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
    
Create Setting Elements
    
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
    
Main Execute
    
    ```csharp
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
            SUP.SettingsDispose();
            return true;
        }
    ```