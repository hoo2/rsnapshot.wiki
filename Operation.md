snapshots and mirroring
-----------------------

User can run rsnapshot manually  to take a backup before a possible disaster

`# rsnapshot commit -d /root/Backup/before_the_disaster/`

Or can cron it with a configuration file 
```
# rsnapshot commit
# rsnapshot push
```

If something goes wrong
----------------------

The user can apply a backup by

`# rsnapshot checkout -s /root/Backup/before_the_disaster/`

If we don't have a manually taken backup we can use the last one from the incremental list

`# rsnapshot checkout`

If this is not enough user can use one older from the list for ex:

`# rsnapshot checkout -s /root/Backup/backup.3/`

[[back|https://github.com/hoo2/rsnapshot/wiki]]