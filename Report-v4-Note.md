# V4 Reporting
This is an example of a reporting module. It fetches, formats, and returns data which can be exported to a file or printed depending on user-configured settings.

As the different available reports have grown in number, it's become apparent that organizing them by name in a single directory will eventuall become impractical. To solve this, a nested structure has been implemented such that we can run an entire group of reports, such as `safari.*`, but also have the ability to run an individual report about cookies, for example: `safari.cookies`.

For version 3, the backups are no longer constrained to iOS versions. It is the responsibility of the implementation to properly detect if it can run or not. Typically, this simply involves attempting to open a file, and if it doesn't exist or corrupt, we reject the promise.

Also in version 3, we're removing the direct dependency of the report on calling the user's selected formatter. Now, this is called after the promise is resolved by the ibackuptool core. As a result of this, we can now call individual reports from each other, or externally.

For example, we can include the ibackuptool core in our programs:

```js
const bt = require('ibackuptool')

// Call the backups.list report.
bt.run('backups.list')
  .then(backups => {
    console.log(backups)
  })
```

For more usage examples, see the API doc [docs/api.md](/docs/api.md)