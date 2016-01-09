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
_Still missing_: Check `clear`-field and `crypt` field. Is the `clear`-field still up to date? What crypt-scheme is used?
put examples?

## Update process
Stop exim, the imap-server and your webserver.

_still missing_: Decide on hash-scheme.

First update your database:
### Database
In the folder `setup/migrations/vexim_*_to_*.sql` you find the corresponding migration scripts. If you run `vexim 1.3`, you need to apply the patch to migrate from `1.3` to `1.5`, then from `1.5` to `2.0.1`, ...

_Still missing:_ password-hash, Schirmacher-patch

### Exim-configuration
There is a new configuration file in `docs/configure`. You need to copy the configuration settings from your old `exim4.conf` (ip address, hostname, database-credentials, exim-user). Rename the file to `/etc/exim4.conf` and try to restart exim.

_Still missing:_ Part to edit depending on which exim is used: https://github.com/vexim/vexim2/pull/102

### Vexim
Copy the new vexim-files from `vexim/` to your web-root, e.g. `/var/www/`. The configuration file changed slightly, so backup the old one:
`mv vexim/variables.php vexim/variables.php.old`
copy the new one:
`cp vexim/variables.php.example vexim/variables.php`
edit `vexim/variables.php` and add the database credentials.

### IMAP
_still missing_: check configuration
