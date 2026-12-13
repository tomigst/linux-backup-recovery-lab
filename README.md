# Linux Backup and Recovery Lab

I used Ubuntu on WSL to back up two sample application files, simulate missing data, and verify that the restored files matched the originals.

## Reproduce the lab

```bash
lab_dir=$(mktemp -d "$HOME/backup-recovery-lab.XXXXXX")
cd "$lab_dir"
mkdir app-data backups
printf 'APP_PORT=8080\n' > app-data/app.conf
printf 'id,name\n1,Test User\n' > app-data/users.csv

tar -czf backups/app-data.tar.gz app-data
tar -tzf backups/app-data.tar.gz

mv app-data app-data-original
tar -xzf backups/app-data.tar.gz
diff -r app-data-original app-data &&
printf 'PASS: Restored files match the originals.\n'
```

## Result

Renaming the original directory simulated missing files at the application path while keeping the originals for comparison. After restoring the backup, `diff -r` confirmed that both restored files matched the originals.

![Terminal output confirming a successful restore](restore-verification.png)
