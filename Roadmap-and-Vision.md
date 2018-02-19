## Vision

The goal of this project is to create an open-source library for extracting data from iOS Backups. This is to allow users to more properly archive and back up data, as well as provide useful forensics functionality. This also serves as documentation as to how the backups function and how to find data inside of them.

## Roadmap
### Short-term goals
- Extraction of more types of data
- Improved messages extraction
- Different reporting formats: `csv`, `plain text`, etc.

### Long-term goals:
- Separated logic to allow for more modular development of reporting types
   - This would involve removal of specific SQL/Plist parsing from the `iphone_backup.js` module and into each report that actually uses the data. 
- Early iOS support (~iOS 4)
- Early iOS manifest support

