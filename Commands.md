
Update backup files:
```BASH
# long command
./webBackup.sh --backup

# short command
./webBackup.sh -b
```

Create a backup archive (optinal with transmission via ssh):
```BASH
# long command
./webBackup.sh --archive-backup --hourly|--daily|--weekly|--monthly

# short command
./webBackup.sh -ab -h|-d|-w|-m

# long command with transmission via ssh
./webBackup.sh --archive-backup --hourly|--daily|--weekly|--monthly --ssh

# short command with transmission via ssh
./webBackup.sh -ab -h|-d|-w|-m -s
```

Update the backup files and create a backup archive (optinal with transmission via ssh):
```BASH
# long command
./webBackup.sh --archive-backup-complete --hourly|--daily|--weekly|--monthly

# short command
./webBackup.sh -abc -h|-d|-w|-m

# long command with transmission via ssh
./webBackup.sh --archive-backupp-complete --hourly|--daily|--weekly|--monthly --ssh

# short command with transmission via ssh
./webBackup.sh -abc -h|-d|-w|-m -s
```