[Dovecot](http://dovecot.org/) is an open source IMAP and POP3 email server for Linux/UNIX-like systems, written with security primarily in mind. This page explains how to configure Dovecot to authenticate users using Vexim database and serve them their e-mail.

Note: **this manual is for Dovecot v.2**. If you are using Dovecot v.1, you should refer to [the other manual](./Server-configuration:-Dovecot-v.1) instead.

In fact, setting Dovecot up to work with Vexim is rather trivial. You have to change the following things in Dovecot configuration files. _If you are using Debian or Ubuntu, your Dovecot configuration resides in `/etc/dovecot/`._ The files are documented rather extensively, so we won't go through everything here.

* The value of `first_valid_uid` must be low enough for virtual users to be able to log in. This setting is set in `conf.d/10-mail.conf` configuration file. Its value must be at least as low as the `uid` of your `vexim` user created during set up of Vexim. Same goes for `first_valid_gid`, although that defaults to `1`, so should not be a problem. Anyway, here's an example:

    ```
    first_valid_uid = 100
    ```
* In the same file, the path to the Maildir has to be specified:
    ```
    mail_location = maildir:/var/vmail/%d/%n/Maildir
    ```

* `sql` password database must be enabled (and other `passdb`'s disabled if you want Dovecot to only serve Vexim virtual users). This is done in the `conf.d/10-auth.conf` file. First of all, you should only allow plaintext passwords if a secured connection (SSL/TLS) is used:
    ```
disable_plaintext_auth = yes
    ```
Then use uncomment the SQL-authentication-backend at the very bottom of it, and adjust the includes as following:

    ```
    #!include auth-system.conf.ext
    !include auth-sql.conf.ext
    #!include auth-ldap.conf.ext
    #!include auth-passwdfile.conf.ext
    #!include auth-checkpassword.conf.ext
    #!include auth-vpopmail.conf.ext
    #!include auth-static.conf.ext
    ```
    Then open `conf.d/auth-sql.conf.ext` and make sure that its `passdb` block is uncommented. It should look somewhat like this:
    
    ```
    passdb {
      driver = sql
      # Path for SQL configuration file, see example-config/dovecot-sql.conf.ext
      args = /etc/dovecot/dovecot-sql.conf.ext
    }
    ```
    You may also uncomment the `userdb` block, which enables `prefetch` user database (but this could break the `doveadm` command):
    
    ```
    userdb {
      driver = prefetch
    }
    ```
* Now, the passdb has to be configured properly. Edit the `dovecot-sql.conf.ext` file as follows (make sure to adjust the `connect` line to reflect your actual setup though):
    ```
    driver = mysql
    connect = host=/var/run/mysqld/mysqld.sock dbname=vexim user=vexim password=CHANGE
    default_pass_scheme = CRYPT
    password_query = \
        SELECT `username` AS `user`, `crypt` AS `password`, \
            `pop` AS `userdb_home`, `uid` AS `userdb_uid`, `gid` AS `userdb_gid` \
        FROM `users` WHERE `username` = '%u'
    user_query = \
        SELECT `pop` AS `home`, `uid`, `gid` \
        FROM `users` WHERE `username` = '%u'
    ```
Another example with quota support (use this without `prefetch`):
    ```
password_query = \
    SELECT `u`.`username` AS `user`, `u`.`crypt` AS `password`, \
            `u`.`pop` AS `userdb_home`, `u`.`uid` AS `userdb_uid`, `u`.`gid` AS `userdb_gid`, \
	    CONCAT('*:bytes=', `u`.`quota`, 'M') AS `userdb_quota_rule`, 'any-cert' AS `starttls` \
        FROM `users` AS `u` \
        JOIN `domains` AS `d` ON `d`.`domain_id` = `u`.`domain_id` \
        WHERE `u`.`username` = '%u' \
            AND `u`.`enabled` = 1 AND `d`.`enabled` = 1 \
            AND `u`.`type` IN ('local', 'piped')

user_query = \
    SELECT `u`.`username` AS `user`, `u`.`crypt` AS `password`, \
            `u`.`pop` AS `home`, `u`.`uid` AS `uid`, `u`.`gid` AS `gid`, \
            CONCAT('*:bytes=', `u`.`quota`, 'M') AS `quota_rule` \
        FROM `users` AS `u` \
        JOIN `domains` AS `d` ON `d`.`domain_id` = `u`.`domain_id` \
        WHERE `u`.`username` = '%u' \
            AND `u`.`enabled` = 1 AND `d`.`enabled` = 1 \
            AND `u`.`type` IN ('local', 'piped')

iterate_query = \
    SELECT `u`.`localpart` AS `username`, `d`.`domain` \
        FROM `maildb_vexim2`.`users` AS `u` \
        JOIN `maildb_vexim2`.`domains` AS `d` ON `d`.`domain_id` = `u`.`domain_id` \
        WHERE `u`.`enabled` = 1 AND `d`.`enabled` = 1 \
            AND `u`.`type` IN ('local', 'piped')
    ```
    Dovecot expects the `SELECT` to return a set of columns with particular names, hence usage of the `AS` keyword above.
    * `password_query` returns all fields that are necessary.
    * `user_query` will be used if you don't enable `prefetch` user database and/or if you use Dovecot LDA to deliver e-mails. Either way, even if that query won't be used, there is no harm in having it defined.
    * `iterate_query` will be used by doveadm to iterate over several accounts. Works only without `prefetch`.

**SSL/TLS encryption** should always be used to protect your mails and login credentials. You can use the same certificates you created for Exim. There is nothing specific to Vexim here, so just follow the official [SSL configuration guide](http://wiki2.dovecot.org/SSL/DovecotConfiguration) from the Dovecot Wiki. For the cipher selection, we recommend to use a current set of "secure" ciphers, [bettercrypto.org](https://bettercrypto.org/) provides some reviewed default configs in a [PDF file](https://bettercrypto.org/static/applied-crypto-hardening.pdf).

Once you have applied all the changes above, you should restart Dovecot and start testing your setup. It should already work!