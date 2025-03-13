We need a symbolic link named `C:\SQLVer\Tools\csc` that points to the Microsoft.Net.Compilers.xxx folder (either the one you installed in the previous step, or one that was already present on your server).

In the PowerShell window, type (or paste) the following and then press Enter:

`cd \SQLVer\Tools`

`cmd /c rmdir .\csc`