This report gets information about apps installed for a backup
- Name: `phone.voicemail`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
  - `extract` (optional) a path string representing a place on disk to extract voicemail recordings to. 
- Output: Array of Objects formatted like below.

```js
{
  id: Number, // ID Number of the record
  date: String, // String representing the date
  sender: String, // Originating phone number
  token: String, // Internal token
  duration: Number, // Duration in seconds 
  expiration: Number, // number representing expiration
  trashed: Number, // number representing trashed date
  flags: Number // Additional flags, use unknown.
}
```