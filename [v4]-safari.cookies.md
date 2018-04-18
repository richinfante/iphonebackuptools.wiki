This report gets information about safari cookies
- Name: `safari.cookies`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  domain: String, // App domain the bookmark is in. (each app has a separate safari context).
  url: String, // Web domain the cookie is attached to
  path: String, // Cookie path
  value: String, // Cookie value
  creation: String, // Creation date string
  expiration: String, // Expiry date string
  flags: String // "none", "secure", "httpOnly", "secure,httpOnly"
}
```