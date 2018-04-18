This report gets calendar event information
- Name: `calendar.events`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  timestamp: String, // Timestamp of the event
  title: String, // Event title
  content: String, // Event notes
  calendarId: Number, // ID of the calendar it's in.
  calendarTitle: String // Title of the calendar 
}
```