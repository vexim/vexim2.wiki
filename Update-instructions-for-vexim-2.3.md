## Backup
Please backup all data that you can revert to your current setup if something fails. This should comprise:
* the mysql-database `vexim`
* the exim configuration folder `/etc/exim4/*`
* the vexim-files `/var/www/vexim`

## Information you will need
### Version of exim
Enter on command line: `exim4 -v`
### Version of vexim
If you don't remember the version you installed, have a look into your database (start this list from the top).
* Your `users`-table doesn't contain a column `status`, you are running `vexim 1.3`
* You don't have the tables `blocklists`, `domainalias` or `domains` then your version is `vexim 1.5`
* You don't have the table `groups` and `group_contents`, then your version is `vexim 2.0.1`
* Everything else is `2.2RC1`, `2.2` or `2.2.1`

### Password-scheme (hash)
The major change is that the `clear` field of the `users` table will be removed. If you still use the `clear`-field, it can be used to generate the hashed password with a current hashing algorithm (e.g. `SHA-512`).
(more information to be put in from https://github.com/vexim/vexim2/pull/72)

In case, you already disabled the clear-text password, you can continue using your crypt-scheme. If you want to change the crypt-scheme without clear-text passwords, this is a bit more complicated.

## Update process
Stop exim, the imap-server and your webserver.

First update your database:
### Database
In the folder `setup/migrations/vexim_*_to_*.sql` you find the corresponding migration scripts. If you run `vexim 1.3`, you need to apply the patch to migrate from `1.3` to `1.5`, then from `1.5` to `2.0.1`, ...
To execute a script, run:
````
mysql -u vexim -p database < setup/migrations/vexim_2.2_to_2.3.sql
````
The script re-hashes the password, therefore the `clear`-field must be up-to-date. In case you disabled it yourself, you must comment out the re-hashing: https://github.com/vexim/vexim2/blob/master/setup/migrations/vexim_2.2_to_2.3_mysql.sql#L39-L41. We are not sure, which versions are in use, so if you are not sure, please ask on our mailing list: https://groups.google.com/forum/#!forum/vexim

There have been several patches. If you used the Schirmacher-patch (https://www.schirmacher.de/display/INFO/improved+Vexim+frontend+and+bug+fixes), you can migrate these settings, you need to uncomment these lines:
https://github.com/vexim/vexim2/blob/master/setup/migrations/vexim_2.2_to_2.3_mysql.sql#L134-L136. For other patches, please use the mailinglist as well: https://groups.google.com/forum/#!forum/vexim

### Exim-configuration
There is a new configuration file in `docs/configure`. You need to copy the configuration settings from your old `exim4.conf` (ip address, hostname, database-credentials, exim-user). Rename the file to `/etc/exim4.conf` and try to restart exim. If you personalized your exim4.conf, you'll have to add that again.

Important: For exim version <4.82, please uncomment this line:
````
 OLD_HEADERS_REMOVE = yes
````
To increase the security, we only allow user authentication via TLS, so you have to make sure that TLS certificates are properly installed:
````
tls_certificate = /etc/exim4/exim.crt
tls_privatekey = /etc/exim4/exim.key
tls_dhparam = /etc/exim4/dhparam.pem
````
To create DH-parameters, use `openssl dhparam -out /etc/exim4/dhparam.pem 2048` (should be more than 1024 bit: 
https://weakdh.org/sysadmin.html). This can take some time.

Start exim again:
````
service exim4 start
````
and check `/var/log/exim4/paniclog` for error. External services provide an excellent help to verify your SSL settings: e.g. https://ssl-tools.net/mailservers

### Vexim
Copy the new vexim-files from `vexim/` to your web-root, e.g. `/var/www/`. The configuration file changed slightly (we added some options), so backup the old one:
`mv vexim/variables.php vexim/variables.php.old`
copy the new one:
`cp vexim/variables.php.example vexim/variables.php`
edit `vexim/variables.php` and add the database credentials (and other settings from your original file).

### IMAP
If you used the `clear`-field to verify passwords, you need to update your configuration. Furthermore we encourage you to enforce a secure connection (TLS/SSL) for authentication.
* [Dovecot](https://github.com/vexim/vexim2/wiki/Server-configuration:-Dovecot)
* [Courier-IMAP](https://github.com/vexim/vexim2/wiki/Server-configuration:-Courier)
