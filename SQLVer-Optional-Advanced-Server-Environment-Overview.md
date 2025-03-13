SQLVer is primarily made up of SQL objects. The basic functionality (of version tracking) as well as most of the utility procedures and functions provided need only have the database objects installed.

However there are some optional advanced features that require some additional installation on the SQL Sever Windows machine. These features include:

1. Building and deploying CLR assemblies directly from a stored procedure (that uses C# source code stored in the database) ...without needing a Visual Studio environment. This is needed especially for the VERY useful GetHTTP functionality. 
1. Hosting arbitrary CLR assemblies that can be called from inside SQL (via the GetHTTP functionality) even though the assemblies cannot run directly inside the SQLCLR environment
1. Utilizing the SQL-based npmjs repository package manager (that is part of the Theas package)

There are more details to know about each of these steps, but here is a high-level outline of how to install the prerequisites for these optional advanced features:

1. [Create a folder C:\SQLVer on the SQLServer](ServerConfig_CreateSQLVerFolder)
1. [Install NuGet](ServerConfig_InstallNuget) (if not already installed)
1. [Install the C# command line compiler (csc.exe) using NuGet](ServerConfig_InstallCSC) (if not already installed)
1. [Create a symbolic link C:\SQLVer\Tools\csc that points to the C# compiler folder](ServerConfig_LinkToCSC)
1. [Copy or install the Microsoft sn.exe utility](ServerConfig_InstallSN)
1. [Install 7-Zip](ServerConfig_Install7Zip)
1. Optionally install the SQLVerCLR.exe server that hosts CLR assemblies used by SQL
1. Optionally Disable Windows Defender (not required and not specific to SQLVer, but avoids performance problems)
