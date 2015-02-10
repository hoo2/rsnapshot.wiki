Installation
============

For examble in a debian system we make sure we have rsync
```
# aptitude install rsync
```
In order to run the script from root, we put the script in a directory already in PATH. We prefer /usr/local/sbin/

```
# mv rsnapshot /usr/local/sbin/rsnapshot
# chown root:root /usr/local/sbin/rsnapshot
# chmod 700 /usr/local/sbin/rsnapshot
```
[[back|https://github.com/hoo2/rsnapshot/wiki]]