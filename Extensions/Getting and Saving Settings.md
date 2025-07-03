
# Get Alternate Setting

This is used when you need to access a setting from another save directory

```cs
 public T GetAlternateSetting<T>(string settingLocation, string key, T defaultValue)
 ```

 ```cs
 T GetSetting<T>(string settingName, T defaultValue);
void SaveSetting(string settingName, object newValue);
void DeleteSetting(string settingName);
```

```cs
public class ProductSettings
    {
        //General 
        public string textBox { get; set; }
        public int scoreValue { get; set; }
        public bool bot { get; set; }
        public double dValue { get; set; }
        public long test_colour33OBS { get; set; }
    }
    
    
productSettings = JsonConvert.DeserializeObject<ProductSettings>(CPH.GetGlobalVar<string>($"{productNumber}_Product_Settings", true));
 string text = productSettings.textBox;
 int score = productSettings.scoreValue;
 bool bot = productSettings.bot;
 double dval = productSettings.dValue;
 long colour = productSettings.test_colour33OBS;
 ```