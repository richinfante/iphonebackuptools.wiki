This report gets all information SMS/iMessage conversations
This is the same as the `messages.conversations` + `messages.messages` report, except all of the messages are nested inside of the conversation data structure for easy analysis.

- Name: `messages.all`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  id: Number, // Chat ID
  date: String, // Last used date
  service: String, // "SMS" or "iMessage",
  chatName: String, // System assigned chat name. either the user's phone/email, or chat######## for groups.
  displayName: String, // User-defined group chat name.
  messages: Array<Message> // see messages.messages report.
}
```

See also:
- [messages.conversations](%5Bv4%5D-messages.conversations): List all SMS and iMessage conversations
- [messages.messages](%5Bv4%5D-messages.messages): List all SMS and iMessage messages in a conversation