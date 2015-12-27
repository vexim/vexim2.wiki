[Courier](http://www.courier-mta.org/imap/) is an open-source IMAP and POP server using the mailbox format. The installation procedure is a little bit different for FreeBSD and Debian:

### Installing Courier-IMAP 2.x on FreeBSD:

We are going to be performing configuration for both IMAP and POP3
below. If you'd like to not run one of these two daemons, you can
simply ignore the steps for its configuration file.
```
      cd /usr/ports/mail/courier-imap && make -DWITH_MYSQL install clean
      cd /usr/local/etc/courier-imap/
      cp imapd.dist imapd
      vi imapd
```

### Installing Courier-IMAP on Debian: 
```
apt-get install courier-imap courier-imap-ssl courier-pop courier-pop-ssl courier-authlib-mysql courier-authdaemon
```

### Configuration:

General Instructions:
Now, replace the following lines:
Replace: `AUTHMODULES="authdaemon"` with: `AUTHMODULES="authmysql"` and replace `AUTHMODULES_ORIG="authdaemon"` with `AUTHMODULES_ORIG=""`. Make the same changes to the pop3d.dist file, after copying it to pop3d.

Now create a file in that directory called authmysqlrc, with the following contents:
````
      MYSQL_SERVER localhost
      MYSQL_USERNAME vexim
      MYSQL_PASSWORD CHANGE
      MYSQL_SOCKET /tmp/mysql.sock
      ** Debian: /var/run/mysqld/mysqld.sock
      MYSQL_PORT 3306
      MYSQL_OPT 0
      MYSQL_DATABASE vexim
      MYSQL_USER_TABLE users
      MYSQL_CRYPT_PWFIELD crypt
      MYSQL_UID_FIELD uid
      MYSQL_GID_FIELD gid
      MYSQL_LOGIN_FIELD username
      MYSQL_HOME_FIELD pop
      MYSQL_NAME_FIELD realname
````

In **FreeBSD** perform these steps to move the startup scripts into
      place, and start the daemons:
      ````cd /usr/local/etc/rc.d
      mv imapd.sh.dist imapd.sh
      mv pop3d.sh.dist pop3d.sh````
and restart the servers:
````
      /usr/local/etc/rc.d/imapd.sh start
      /usr/local/etc/rc.d/pop3d.sh start
````
In **Debian**, just restart the daemons:
````
      for i in /etc/init.d/courier*; do $i restart; done
````

### Connection via SSL
It's highly recommended to use an encrypted connection to retrieve your mails. You can use a self-signed certificate which you need to import at the first use or you get a official certificate. We suppose you have your private keyfile `example.com.key` and your (public) certificate `example.com.crt`. You need to put the certificate and the key into one file imapd.pem:
````
cat /etc/ssl.key/example.com.key /etc/ssl.crt/example.com.crt >> /etc/courier/imapd.pem
````
Make sure that the certificate is only accessible for root:
````
chown root.root /etc/courier/imapd.pem
chmod 400 /etc/courier/imapd.pem
````
Make sure that the line `TLS_CERTFILE=/etc/courier/imapd.pem` is uncommented in `/etc/courier/imap-ssl`. It is worth checking further parameters in this file. The DH-parameter is often not 1024 bit or higher, in that case build a new one (at least 1024 bit):
`openssl dhparam -out dhparams.pem 2048`
You can enforce an encrypted connection:
`IMAP_TLS_REQUIRED=1`

For **POP3**, the procedure is similar, the certfile `pop3d.pem` is identical to `imapd.pem`.

After all changes, please restart courier-*.

_still missing (or good links): recommended ciphers, disable sslv2/3_.
