It is relatively simply to migrate an old report to v4. There are a few major changes to be aware of:
- Reliance on backup versions or iOS versions is deprecated. reports should instead try all methods and merge the results.
- Reports are no longer responsible for formatting the output. Instead, they declare a public API which allows the core to retrieve a uniform object based on the underlying raw data. 
- The main reporting function returns a promise which resolves to raw backup data.
- The main report entrypoint was renamed to run()
- v4 Reports can be run as sub-reports, using the `lib.run()` function.
- file lookup APIs have been slightly been renamed for ease of use.

## v4 Report Examples
There are examples of the new report module format [in the _example.js report](https://github.com/richinfante/iphonebackuptools/blob/feature/report-groups/tools/reports/_example.js), as well as [on the wiki](V4-API)

## Steps
#### 1. Copy the old `formatter.columns` declaration to the main module, exporting it as `output`. All these properties should follow JavaScript `camelCase` naming conventions wherever possible.

This:
```js
 // (in the reporting function)
 var result = program.formatter.format(apps, {
    program: program,
    columns: {
      'Bundle ID': el => el.bundleID,
      'Bundle Path': el => el.path
    }
})
```

Becomes:
```js
module.exports = {
... 

  output: {
    bundleID: el => el.bundleID,
    path: el => el.path
  }
}
```

#### 2. Refactor database opening to use promises.
```js
var db = backup.getDatabase(DB_FILEID)
// ... use it
```

becomes:

```js
backup.openDatabase(DB_FILEID)
   .then(db => {
      // ...use it
      resolve(data)
   })
   .catch(reject)
```

