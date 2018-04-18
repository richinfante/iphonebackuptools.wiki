This report gets information about safari's open tabs
- Name: `safari.open_tabs`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  title: String, // Webpage title
  url: String, // Web page full URL
  lastViewedTime: String, // Time last viewed string.
}
```