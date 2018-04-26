__The V4 reports are not available yet, currently a work in progress on the `feature/report-groups` branch__

__Each report's associated online documentation can by clicking it's name.__

- Backups
   - [backups.list](%5Bv4%5D-backups.list): List of all backups

- Backups
   - [backup.status](%5Bv4%5D-backup.status): Gets a backup's status
   - [backup.manifest](%5Bv4%5D-backup.manifest): Gets a backup's manifest plist
   - [backup.info](%5Bv4%5D-backup.info): Gets a backup's info
   - [backup.files](%5Bv4%5D-backup.files): Gets a backup's files list
- System
  - [system.wifi](%5Bv4%5D-system.wifi): List associated wifi networks and their usage information
  - [system.bluetooth_devices](%5Bv4%5D-system.bluetooth_devices): List known bluetooth devices
  - [system.pushstore](%5Bv4%5D-system.pushstore): List pushstore contents
  - [system.apps](%5Bv4%5D-system.apps): List all installed applications and container IDs.
  - [system.geofences](%5Bv4%5D-system.geofences): List local geofences used for triggers
- Phone
  - [phone.calls](%5Bv4%5D-phone.calls): List all call records contained in the backup.
  - [phone.calls_statistics](%5Bv4%5D-phone.calls_statistics): Get statistics about all calls
  - [phone.address_book](%5Bv4%5D-phone.address_book): List all address book records contained in the backup.
  - [phone.speed_dial](%5Bv4%5D-phone.speed_dial): Show Speed dial contact information
  - [phone.voicemail](%5Bv4%5D-phone.voicemail): List all or extract voicemails on device
- Notes
  - [notes](%5Bv4%5D-notes): List all iOS notes
- Photos
  - [photos.locations](%5Bv4%5D-photos.locations): List all photo geotag's GPS locations
- Calendar
  - [calendar.events](%5Bv4%5D-calendar.events): List all calendar entries
- Messages
  - [messages.all](%5Bv4%5D-messages.all): List all SMS and iMessage conversations, nesting items. This may be **SLOW**, and is **ONLY** compatible with the JSON formatter.
  - [messages.conversations](%5Bv4%5D-messages.conversations): List all SMS and iMessage conversations
  - [messages.messages](%5Bv4%5D-messages.messages): List all SMS and iMessage messages in a conversation
  - `messages.conversations_full` [deprecated]: List all SMS and iMessage conversations and their messages (dump only)
- Safari
  - [safari.history](%5Bv4%5D-safari.history): List all web history
  - [safari.bookmarks](%5Bv4%5D-safari.bookmarks): List all Safari bookmarks
  - [safari.open_tabs](%5Bv4%5D-safari.open_tabs): List open Safari tabs when backup was made
  - [safari.recent_searches](%5Bv4%5D-safari.recent_searches): Show Safari recent searches
  - [safari.cookies](%5Bv4%5D-safari.cookies): List all iOS cookies

### Third-party reports (non-apple)
- Facebook
  - `facebook.profile`: Show Facebook Messenger user id
  - `facebook.messenger.friends`: Show Facebook Messenger friends

- Instagram
  - `instagram.profile`: Show Instagram profile/user data
  - `instagram.recent_searches`: Show Instagram recent searches coded data
  - `instagram.following_users_coded`: Show Instagram following users coded data
  - `instagram.fb_friends`: Show Instagram and Facebook friends data

- Gmail
  - `gmail.accounts`: Show Gmail account(s) information
  - `gmail.shared_contacts`: Show Gmail account(s) shared contacts information

- Spotify
  - `spotify.searches`: List associated Spotify account and its usage information

- Waze
  - `waze.favorites`: List Waze app favorite places
  - `waze.places`: List Waze app places
  - `waze.recents`: List Waze app recent destinations

- Skype
  - `skype.accounts`: Show Skype accounts
  - `skype.calls`: Show Skype calls

- Viber
  - `viber.contacts`: List Viber contacts
  - `viber.calls`: List Viber calls
  - `viber.messages`: List Viber messages