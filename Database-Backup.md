# Database Backup
Read this: https://www.postgresql.org/docs/current/backup-dump.html

```
pg_dump dbname > dumpfile
```

Use ProcessBuilder to run the command line thingy: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ProcessBuilder.html

I don't know how you wanna handle the backup:

```
psql -X dbname < dumpfile
```

The 🐔 file contains this:
backup_folder_location << the location of the back up folder>>
last_backup_date       << the date of the last backup >>
backup_interval        << the number of days in-between each new back up (if one was created on June 10 and interval is 5, then create one on June 15) >> 
