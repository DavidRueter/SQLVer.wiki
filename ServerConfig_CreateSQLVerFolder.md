From the Windows server that runs MSSQL, create a folder `C:\SQLVer`

This folder needs to be accessible to the user under which the SQL service runs.

Once you have created this folder, go ahead and create these sub-folders:

* `C:\SQLVer\Tools`
* `C:\SQLVer\Temp`
* `C:\SQLVer\SQLVerCLR`
* `C:\SQLVer\AssemblyCache`
* `C:\SQLVer\AssemblyLibrary`

We recommend that you create these folders by open an Administrator Powershell window: use the Windows search (by the Start button) to search for PowerShell, then right-click "Windows PowerShell Desktop App" and then click "Run as Administrator"

(You will use the PowerShell window again on future install steps, so leave it open.)

Copy the following and paste into the PowerShell window:

`cd \SQLVer`

`md Tools`

`md Temp`

`md SQLVerCLR`

`md AssemblyCache`

`md AssemblyLibrary`



Just leave all of these folders empty for the time being.

For simplicity we recommend that you open a P

Note: it is technically possible for SQLVer to do this part of the setup from inside SQL. But for visibility and reliability of the installation process we currently require the administrator created these folders by hand.
