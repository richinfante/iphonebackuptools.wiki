This report gets safari's web history
- Name: `safari.history`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  timestamp: String, // String representing visited time
  origin: String, // Webpage root
  url: String, // Full URL to visited page
  title: String // Title of visited page
}
```