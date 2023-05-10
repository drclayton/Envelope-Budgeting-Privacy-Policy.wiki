# Initial replication on server
- if no snapshot location is created, use E:\ReplData as the snapshot folder.
- the distribution database name is usually 'distribution'.
- E:\SQL_Data is the location for the distribution database file.
- D:\SQL_Logs is the location for the distribution database log file. (Use E:\ if D:\ does not exist).
- if an error occurs regarding 'no remote user mapped to local user (null)' run the following command: ```ALTER SERVICE MASTER KEY FORCE REGENERATE ```

# Creating the publication
- Right click Local Publications, select the database. 
- Choose transactional publication, choose the tables, add filters by table 1 by 1. 

> ##### If changing the destination table name
> When you get to article dialog, right click the table, click the 'Set properties of this table', and in the Destination Object section, change the 'Destination object name' to the desired table name.

- Check 'Create a snapshot immediately'.
- Check 'Schedule the Snapshot Agent' and change the settings to the following, but enter a different random time.
![[SnapshotAgentSchedule.jpg]]
- Snapshot agent security should be 'Run under the SQL Server Agent service account'.

# Creating the subscription
- Right click on the publication and choose New Subscriptions. 
- Select the database and choose to Run all agents at the distributor (push). 
- Add subscriber and connect to SQLPUB (or whatever database the subscription lives).
- Select Database you want the table replicated to, or select New Database for the Subscription database and enter the database name.
- Click 3 dots and choose 'Run under the SQL Server Agent service account'.
- Right click Local Publications, launch replication monitor, expand NCGASQLBA (or publication database) tree,  reinitialize with new snapshot.
- under the warnings tab, change the threshold from 30 seconds to 30 hours.

# Replicating a view
- We don't add views to the replication job.
- Create the view manually on SQLPUB.

# Misc
- Reinitializing an initial replication will re-copy the data, which could fill up the log.
- To disable the replication jobs, go to SQL Agent Jobs, find them and disable them. (named NCGASQLBA - DocumentSites...). Preferably in order of Distribution, Log Reader, then Snapshot.
- Editing a replication filter will require reinitialization.

