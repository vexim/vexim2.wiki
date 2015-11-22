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

### Rename the Spam-folder to Junk
Why? Some mail clients use `Junk` as the Spam-folder by default, so you might want exim to move spam mails to the `Junk` folder instead of `Spam`.
Go to your main exim configuration file (or conf.d/router/249_vexim_ditch_routers)
 and change this line:
````
 data = ${lookup mysql{select concat(smtp,'/.Spam') \ 
````
into
````
 data = ${lookup mysql{select concat(smtp,'/.Junk') \ 
````
