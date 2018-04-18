This report gets information about safari recent searches
- Name: `safari.recent_searches`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  searchString: String, // Search query,
  date: String // The date the search was run
}
```