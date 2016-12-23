# Windows Subsystem for Linux

To solve **Error while moving old database out of the way** when doing `apt update`

From the [issue on BashOnWindows](https://github.com/Microsoft/BashOnWindows/issues/640)

`chmod g+w /var/cache/app-info/xapian/default -R`