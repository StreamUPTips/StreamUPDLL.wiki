Welcome to the StreamUPDLL wiki!

This is only to be used with the permission of StreamUP Team Members. 

Support will not be given to those who do things without permission.

Collaborators, use the appropriate channels for support on the DLL

# How to use the DLL

## Make sure you have the DLL

First thing is obviously to make sure you have the DLL, all our products are packaged with the Library updater so users will have easy access.

## Make sure you add the using

```cs
using StreamUP;
```

## Initialise our Library in code.

```cs
public StreamUpLib SUP;
public void Init()
    {
        SUP = new StreamUpLib(CPH, "sup000");
    }
```

## Use Methods

```cs
SUP.LogInfo("This is logging");
```