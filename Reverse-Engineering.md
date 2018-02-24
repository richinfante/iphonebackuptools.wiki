# Reverse Engineering Backups

This toolkit now contains a feature which is helpful for reverse engineering iOS backups (for iOS 10+). Included within the manifest report is a feature which allows extraction of all of the files in the backup.

This snippet will export all of the files in the backup.
The top-level folders that are exported correspond to the individual app domains that are included in the backup.

```bash
ibackuptool -b $UDID -r manifest --extract EXPORTED/
```

Once a file is identified to contain data, a function can be created for extracting it inside of the `iphone_backup.js` file.