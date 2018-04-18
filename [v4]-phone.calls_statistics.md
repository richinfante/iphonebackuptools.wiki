This report gets information about call statistics
- Name: `phone.calls_statistics`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Object formatted like below.

The units of these are believed to be seconds.

```js
{
  "timerAll": Number,  // "All" timer. Always seems to be 0.
  "timerIncoming": Number, // "Incoming" timer
  "timerLast": Number, // "Last" timer
  "timerOutgoing": Number, // "Outgoing" timer
  "timerLifetime": Number // "Lifetime" timer
}
```