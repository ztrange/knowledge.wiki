## Mongodump
`mongodump --db mongodevdb --username mongodevdb --password YourSecretPwd`

## Mongorestore
`mongorestore --db mongodevdb --username mongodevdb --password YourSecretPwd --drop /backup/dump`

### Options
- --drop Drop existing collections before restoring
- --noIndexRestore Restore without indexes