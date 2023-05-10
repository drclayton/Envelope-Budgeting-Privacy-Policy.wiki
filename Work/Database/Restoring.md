# Restoring a database 

- Location for restored files: \\\\ncgasqlba2\\F$\\NCGASQLBA

- Right click Databases, Restore Database..., Select Device, add the .bak file from the above location. 
	- If restoring to a backup, rename the destination database and make sure the 'Restore As' filenames are updated in the Files tab.
	- Also, be very careful of the Options "Overwrite the existing database" and "Take a tail-log backup before restore". Both of those should be Unchecked!

- Run under sql server agent


https://dba.stackexchange.com/a/254817