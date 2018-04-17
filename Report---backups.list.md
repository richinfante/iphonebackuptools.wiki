This report lists all of the backups that are stored in the currently configured basepath.
- Name: `backups.list`
- Parameters: none
- Output: Array, composed of objects with the following fields:

```js
{
  udid: String, // Backup ID (derived from device udid)
  encrypted: Boolean, // Is the backup encrypted?
  date: String, // String representing the date it was taken
  deviceName: String, // Name of the device
  serialNumber: String,  // Serial Number
  iOSVersion: String, // iOS Version
  backupVersion: String // Backup Version
}
```