This report gets information about bookmarks
- Name: `safari.bookmarks`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  id: Number, // Bookmark ID
  title: String, // Webpage title, extracted from <title> tag.
  url: String, // Webpage URL
  parent: String, // Parent folder
}
```