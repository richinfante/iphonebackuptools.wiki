This report gets information about a specific backup.
- Name: `backup.info`
- Parameters
  - `backup` can be a string representing the ID, or a `Backup3` instance.
- Output: Object formatted like below.

```js
{
  buildVersion: String, // iOS Build string: e.g. 15B202
  deviceName: String, // String representing the device name
  displayName: String, // String representing the device name
  guid: String, // A unique identifier
  installedApplications: Array<String>, // An array of installed bundle IDs
  lastBackupDate: String, // Date the last backup was taken
  productName: String, // Product name string, e.g. "iPad Air 2"
  productType: String, // Product type string, e.g. "iPad5,3"
  productVersion: String, // iOS version string. e.g. "11.1.2"
  serialNumber: String, // iOS Device serial number
  targetIdentifier: String, // iOS Device UDID
  targetType: String, // type, seems to be fixed to "Device"
  uniqueIdentifier: String // iOS Device UDID (uppercased),
  iTunesSettings: Object, // iTunes settings object, usually empty.
  iTunesVersion: String // iTunes Version string used to capture the backup
}
```