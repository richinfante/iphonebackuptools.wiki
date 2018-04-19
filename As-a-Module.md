__Note: API v4 is currently in development, and is on branch `feature/report-groups`__

## Running as an external module
To read more about the design decisions that went into v4, read [here](Report-v4-Note)

Currently, the only exported function is the `run()` function, documented below. It returns a promise, which then resolves to the raw data.

## Library
The library exposes the `run` function, which allows you to execute a report. It returns a promise which allows you to access the data from the report. ```js
/**
 * Public interface for the run function.
 *
 * @param {string} report - the report id.
 * @param {Object=} options - report options
 * @return {Promise.<Object>}
 */
export function run(report, options)
```

There are a few pre-defined options keys which may be accepted as part of the second run parameter. These key are documented in the individual report docs.
```js
{
  raw: Boolean, // Optional, allows you to get raw iOS data
  backup: String | Backup, // Backup ID or Backup instance for running, if required
  filter: String, // Filter string
  id: String, // Filter ID
  extract: String // Allows extraction of files from the backup, if allowed.
}

```

### Usage examples:

```js
const bt = require('ibackuptool')

// Call the backups.list report.
bt.run('backups.list')
  .then(backups => {
    // Gives you a list of backups.
    console.log(backups)
  }
  
// Call the backup.info report.
// You must provide a backup parameter to this module.
// Most modules will require this.
bt.run('backup.info', { backup: '<backup id here>' })
  .then(info => {
    // Gives you the formatted info about the backup
    console.log(info)
  })

// Call the backup.info report.
// You must provide a backup parameter to this module.
// Most modules will require this.
bt.run('backup.info', { backup: '<backup id here>', raw: true })
  .then(content => {
    // Gives you the raw contents of the backup Info.plist file.
    console.log(content)
  })
