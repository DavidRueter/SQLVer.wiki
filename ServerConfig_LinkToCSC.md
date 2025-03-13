We need a symbolic link named `C:\SQLVer\Tools\csc` that points to the Microsoft.Net.Compilers.xxx folder (either the one you installed in the previous step, or one that was already present on your server).

In the PowerShell window, type (or paste) the following and then press Enter:

```
cd \SQLVer\Tools
cmd /c rmdir .\csc
cmd.exe /c mklink /D "C:\SQLVer\Tools\csc" "C:\SQLVer\Tools\Microsoft.Net.Compilers.4.2.0\tools"
```

But in the last line be sure that the folder name (i.e. version number) exactly matches the folder where your C# compiler resides.

_**You will use the PowerShell window again on future install steps, so leave it open.**_