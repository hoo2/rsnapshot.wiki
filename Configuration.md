Configuration
=============
 
rsnapshot can read a configuration file(/etc/rsnapshot.conf) if exist. The format is:
```
VAR=VALUE
#comment
```

The user can select:

`MAX_BACKUP_NUMBER`
The maximum number if incremental backup rsnapshot keep in the local directory.

`SOURCE_DIR`
The source directory from which rsnapshot takes backup

`BACKUP_DIR`
The destination directory in which rsnapshot keeps backups.

`EXCLUDE_FILE`
rsnapshot exclude file and directory list. For example

`LOG_FILE`
Log file name

`RSYNC_USER`
Select the user who runs rsync to the remote location when invoking push/pull.
The full path is $RSYNC_USER@$REMOTE_HOST:$REMOTE_DIR

`REMOTE_HOST`
Select the host for rsync when invoking push/pull.
The full path is $RSYNC_USER@$REMOTE_HOST:$REMOTE_DIR

`REMOTE_DIR`
Select the remote directory in the $REMOTE_HOST.
The full path is $RSYNC_USER@$REMOTE_HOST:$REMOTE_DIR

`ROTATION_STRING`
Select the string.<number> for the incremental backups

An example of configuration file:
```
MAX_BACKUP_NUMBER=14
SOURCE_DIR=/
BACKUP_DIR=/root/Backup/
EXCLUDE_FILE=/etc/rsnapshot.exclude
LOG_FILE=/var/log/rsnapshot.log

RSYNC_USER=root
REMOTE_HOST=name.host.net
REMOTE_DIR=/home/mybackup/

ROTATION_STRING=backup
```

[[back|https://github.com/hoo2/rsnapshot/wiki]]