This report gets phone speed dial contacts list
- Name: `phone.speed_dial`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  actionType: String, // Usually not applicable
  contactName: String, // Contact's name
  value: String // Typically the user's phone number or email.
}
```