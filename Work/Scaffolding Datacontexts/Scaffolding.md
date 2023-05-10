# .net core
- Create folder in the DataContexts project of CodeRepository to the name of the database needing scaffolded. 
- Make sure the startup project is set to DataContexts.
- Make sure the Default project dropdown shows .NET Core\DataContexts    
- On the Package Manager Console tab, CD to the folder just created.     
- Change the code below from "PrintingServices" to the folder name created.     
- Copy and paste the code below in the Package Manager Console line.     
- If you are overwriting/updating an existing data model, discard unneeded changed in Fork. Otherwise do the following:
	- Copy the context that has a sConnectionString parameter from other context files.   
	- Copy and overwrite the OnConfiguring function from other context files.     

```
Scaffold-DbContext "Server=NCGASQLBA;Database=PrintingServices;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir "PrintingServices" -ContextDir "PrintingServices" -UseDatabaseNames -Force 
```

or in command prompt, cd to the CodeRepository folder and run this command:

```
dotnet ef dbcontext scaffold --project "DataContexts"  "Server=NCGASQLBA;Database=BillStatusTest;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer --output-dir "BillStatus" --context-dir "BillStatus" --force --use-database-names --no-pluralize --verbose
```

- To only scaffold only certain tables, append -t tableName to the end for each table.

# .net framework
- steps taken from https://stackoverflow.com/a/54184578
- instead of using the built in update model in VS, manually update the files.

1.  Right click on the *.edmx file and open with Visual Studio's XML editor (or Notepad/Notepad++/Textpad).    
2.  Search for the text `<EntityType Name="YourTableNameToAddColumn">`.    
3.  Add the property e.g.: `<Property Name="YourNewColumnName" Type="varchar" MaxLength="64" />` (these ones are SQL types, see existing columns for an example of how they should look).    
4.  Search for the text again `<EntityType Name="YourTableNameToAddColumn">`, there is a second one.    
5.  Add the property e.g.: `<Property Name="YourNewColumnName" Type="String" MaxLength="64" FixedLength="false" Unicode="true" />` (these ones are EF types, see existing columns for an example of how they should look).    
6.  Search for the text `<MappingFragment StoreEntitySet="YourTableNameToAddColumn">`.    
7.  Add mapping to the new column `<ScalarProperty Name="YourNewColumnName" ColumnName="YourNewColumnName"/>` (Note: these are in reverse order, newest first)    
8.  Save the *.edmx file    
9.  After that update the edmx model of your table in the (auto-generated) entity framework .cs files `public string YourNewColumnName { get; set; }`