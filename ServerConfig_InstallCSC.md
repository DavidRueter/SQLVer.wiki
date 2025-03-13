In the PowerShell window, type (or paste) the following and then press Enter:

```
cd \SQLVer\Tools
.\nuget install Microsoft.Net.Compilers
```

This will result in a folder named Microsoft.Net.Compilers.xxx being created in C:\SQLVer\Tools

Make note of the specific folder name (such as Microsoft.Net.Compilers.4.2.0 ), as the folder name is version-specific.

_**You will use the PowerShell window again on future install steps, so leave it open.**_

Note: if you already have the C# command line compiler `csc.exe` installed elsewhere on the server, it is not absolutely required that you install another copy using these instructions. But you will need to know the full path to the `csc.exe `file.