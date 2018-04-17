This report gets information about apps installed for a backup
- Name: `system.apps`
- Parameters
  - `backup` can be a string representing the ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  bundleID: String, // The app or plugin's bundle id
  path: String // The path (null if not present)
}
```