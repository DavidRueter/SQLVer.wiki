From the Windows server that runs MSSQL, create a folder `C:\SQLVer`

This folder needs to be accessible to the user under which the SQL service runs.

Once you have created this folder, go ahead and create these sub-folders:

* `C:\SQLVer\Tools`
* `C:\SQLVer\Temp`
* `C:\SQLVer\SQLVerCLR`
* `C:\SQLVer\AssemblyLibrary`
* `C:\SQLVer\AssemblyCache`

Just leave all of these folders empty for the time being.

For simplicity we recommend that you open a P

Note: it is technically possible for SQLVer to do this part of the setup from inside SQL. But for visibility and reliability of the installation process we currently require the administrator created these folders by hand.
