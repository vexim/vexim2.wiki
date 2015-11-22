### Mails to root
By default, no mails for user `root` are delivered. A lot of system messages addressed to root wouldn't be delivered but you can forward these mails instead. `/etc/aliases` contains all the aliases for system users, just add a line at the end for user `root`:
````
# /etc/aliases
mailer-daemon: postmaster
postmaster: root
nobody: root
hostmaster: root
usenet: root
news: root
webmaster: root
www: root
ftp: root
abuse: root
noc: root
security: root
root: postmaster@example.org
````