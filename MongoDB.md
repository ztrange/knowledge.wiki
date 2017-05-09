# Backup and Restore
https://docs.mongodb.com/manual/tutorial/backup-and-restore-tools/
http://www.thegeekstuff.com/2013/09/mongodump-mongorestore
http://stackoverflow.com/questions/27933169/create-mongo-backup-restore-without-indexes

## Mongodump
`mongodump --db mongodevdb --username mongodevdb --password YourSecretPwd`

## Mongorestore
`mongorestore --db mongodevdb --username mongodevdb --password YourSecretPwd --drop /backup/dump`

### Options
- --drop Drop existing collections before restoring
- --noIndexRestore Restore without indexes

# Operations
Remove an array element by index
```
db.lists.update({}, {$unset : {"interests.3" : 1 }})
db.lists.update({}, {$pull : {"interests" : null}})
```