# Core Extensions

## Colour Extensions

```csharp
bool GetContrastingColourLong(long inputColour, out long contrastingColourLong);
bool GetRandomColourHex(out string hexColour);
```

## Cropping Calculations

```csharp
int CropCalculation(int maxSourceWidth, double current, double goal);
```

## Currency Converter

```csharp
bool ConvertCurrency(decimal inputAmount, string fromCurrency, string toCurrency, out decimal convertedAmount);
bool TryGetCurrencyExchangeRate(string fromCurrency, string toCurrency, out decimal exchangeRate);
bool GetLocalCurrencyCode(out string localCurrencyCode);
bool GetCurrencySymbol(string inputCurrencyCode, out string currencySymbol);
string StringifyCurrencyWithSymbol(decimal amount, string currencyCode);
```

## Custom Triggers

```csharp
void SetCustomTriggers(List<CustomTrigger> customTriggers);
```

- Custom Trigger Class
    
    ```csharp
       public class CustomTrigger
        {
            public string Name { get; set; }
            public string Code { get; set; }
    
            public string[] TriggerCategory { get; set; }
    
            public CustomTrigger(string name, string code, string[] triggerCategory)
            {
                Name = name;
                Code = code;
                TriggerCategory = triggerCategory;
            }
    
        }
    ```
    
- Example Method
    
    ```csharp
        public void SetGenericCurrencyTriggers()
            {
                string[] categories = {"StreamUP", "Currency" };
                List<CustomTrigger> customTriggers = new List<CustomTrigger>
                {
                    new("Generic Fail", "currencyFail" ,categories),
                    //new("Points Updated","pointsUpdate" ,categories)
                };
                SetCustomTriggers(customTriggers);
    
            }
    ```
    

## File ReadWrite

```csharp
bool CreateFile(string fileLocation, string fileName);
bool ClearTextFile(string filePath, out int totalLines);
void DeleteFile(string filePath);
bool DeleteLines(string filePath, int count = 1);
bool DeleteLine(string filePath, int index = 0);
string[] ReadAllLines(string filePath);
int GetLinesCount(string filePath);
string ReadText(string filePath);
string[] ReadLines(string filePath, int count = 1);
string ReadRandomLine(string filePath, bool remove = false);
void TextFileAppend(string filePath, string text);
void TextFileWrite(string filePath, string text);
void WriteAtLine(string filePath, string text, int index = -1);
void WriteLines(string filePath, string[] lines);
void WriteLinesAppend(string filePath, string[] lines);
void WriteLinesAtLine(string filePath, string[] linesToInsert, int index = -1);
string[] ShuffleLines(string filePath);
int[] GetIndex(string filePath, string value, out int first);
```

## Folder Extensions

```csharp
string GetRandomAudioFromFolder(string folderPath);
string GetRandomImageFromFolder(string folderPath);
string GetRandomVideoFromFolder(string folderPath);
string GetRandomFileFromFolder(string folderPath);
string GetRandomTextFileFromFolder(string folderPath);
```

## Group Extensions

```csharp
List<GroupUser> GetRandomUsersFromGroup(string groupName, int count = 1);
GroupUser GetRandomGroupUser(string groupName);
```

## Image Trimmer

```csharp
bool TrimImagePng(string filePath);
```

## Json Helper

```csharp
bool ParseJsonToArguments(string jsonString, string prefix = "parse");
```

## Logging

```csharp
void LogDebug(string message);
void LogError(string message);
void LogInfo(string message);
```

## Message Outputting

```csharp
void SendMessageToAll(string message, bool bot = true);
void SendMessageToPlatform(string message, Platform platform, bool bot = true , string broadcastId = null );
void SendMessageBack(string message, bool bot = true, string broadcastId = null);
```

## Number Extensions

```csharp
List<int> GetRandomNumbers(int min, int max, int count = 1)
```

## String Formatting

```csharp
string ArgumentReplacement(string message);
string RawWithInputsRemoved(int inputsToRemove, bool decoded = false);
bool RemoveUrlFromString(string inputText, string replacementText, out string outputText);
bool ContainsIgnoreCase(List<string> users, string user);
string ToOrdinalSuffix(string word);
string RemoveDiacritics(string text);
```

## Utilities

```csharp
string GetStreamerBotFolder();
bool RemoveUrlFromString(string inputText, string replacementText, out string outputText);
T GetValueOrDefault<T>(IDictionary<string, object> dict, string key, T defaultValue = default);
bool GetProductObsVersion(string sceneName, string sourceName, int obsConnection, out string productVersion);
bool SetProductObsVersion(string sourceName, string versionNumber, int obsConnection);
string CreateGUID(int count = 12);
```

## Variable Extensions

```csharp
T GetUserVariable<T>(string userName, string varName, Platform platform, bool persisted, T defaultValue);
T GetUserVariableById<T>(string userId, string varName, Platform platform, bool persisted, T defaultValue);
bool SetUserVariable(string userName, string varName, object value, Platform platform, bool persisted);
bool SetUserVariableById(string userName, string varName, object value, Platform platform, bool persisted);
T GetGlobal<T>(string varName, bool persisted, T defaultValue);
T TryGetValueOrRandom<T>(IEnumerable<T> collection, int index = -1);
```