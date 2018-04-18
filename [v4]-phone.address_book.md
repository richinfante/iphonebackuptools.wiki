This report gets information about apps installed for a backup
- Name: `phone.address_book`
- Parameters
  - `backup` can be a string representing the backup ID, or a `Backup3` instance.
- Output: Array of Objects formatted like below.

```js
{
  id: Number, // ID of the record
  first: String, // Contact's first name
  last: "Foreman", // Contact's last name
  organization: String, // Organization
  phoneWork: String, // Work Phone (null if not present)
  phoneMobile: String, // Mobile Phone (null if not present)
  phoneHome: String, // Home Phone (null if not present)
  email: String, // Email (null if not present)
  createdDate: String, // Date created string
  note: String, // Note string
  picture: Boolean // Boolean representing if a contact picture is set.
}
```