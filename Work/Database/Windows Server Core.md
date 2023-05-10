# Updating SQL Server
* Find the latest cumulative update here: [Microsoft SQL Server Versions List](https://sqlserverbuilds.blogspot.com/#sql2019x)
* Download and move the installation package to a location on the server, such as \\NCGASQLBA\E$\SQLUpdatePackages
* Install the update using the command prompt way: [Installing Updates from the Command Prompt - SQL Server | Microsoft Docs](https://docs.microsoft.com/en-us/sql/database-engine/install-windows/installing-updates-from-the-command-prompt?view=sql-server-ver15)
* `SQLServer2019-KB5007182-x64.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch /AllInstances`