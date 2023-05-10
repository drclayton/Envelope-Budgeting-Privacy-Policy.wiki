Command to [run a scheduled task using a Managed Service Account](https://blog.simonw.se/using_standalone_managed_service_accounts_for_scheduled_tasks/) (MSA): 

schtasks /Change /TN ScheduledTaskName /RU "domainMyRunAsAcount$" /RP "" 

Example: 
```
schtasks /Change /TN "NCGA\SOG Import" /RU "NCGAWebApp$" /RP "" 
```
