Whenever creating or deleting a database:
~~Edit the _DBA_Routines..ksp_DumpAllDatabasesToDiskEncrypted stored procedure in the database and increase the @DBExpected variable. 
This is also needs to be done when you delete a database except you need to decrease the value of the variable.~~

If a database is being backed up monthly, make sure to add its name to the \_DBA_Routines..DatabasesBackedUpMonthly table.