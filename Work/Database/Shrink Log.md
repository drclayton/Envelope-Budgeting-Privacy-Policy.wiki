# Shrinking the log command
```SQL
Use [DocumentSites];
Declare @LogName varchar(100); 
select @LogName=name from sysfiles where status & 0x40 = 0x40; 
Print @LogName; 
alter database [DocumentSites] set recovery simple; 
DBCC SHRINKFILE(@LogName,1); 
alter database [DocumentSites] set recovery full;

--NCGASQLBA
--backup database [DocumentSites] to Disk = '\\ncgasqlba2\F$\NCGASQLBA\DocumentSites.bak' with format, ENCRYPTION (ALGORITHM = AES_256, SERVER CERTIFICATE = SQLBackupCertificate2019), init

--NCGASQLPUB
--backup database [DocumentSites] to Disk = '\\ncgasqlba2\F$\NCGASQLPUB\DocumentSites.bak' with format, ENCRYPTION (ALGORITHM = AES_256, SERVER CERTIFICATE = SQLBackupCertificate), init

```