This report gets location information about photos stored in the photos app
- Name: `photos.locations`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  time: String, // String representing capture time
  latitude: Number, // Latitude of the photo (-180 if not set)
  longitude: Number, // Longitude of the photo (-180 if not set)
  file: String // Name of the photo file.
}
```