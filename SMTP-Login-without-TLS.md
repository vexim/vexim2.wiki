For security reasons, we disabled logins via non-encrypted smtp connections except for localhost. We highly discourage the use of it but in some cases, it could be useful with limited risks (old printer devices on local networks):

Login from fixed IP or subnet (e.g. local network `192.168.1.1/24`), use this after `begin authenticators` in your `exim4.conf`.

    plain_virtual_exim:
      driver = plaintext
      public_name = PLAIN
      server_condition = ${if crypteq{$auth3}{${lookup mysql{ \
                         SELECT crypt FROM users \
                         WHERE username = '${quote_mysql:$auth2}' \
                         AND enabled = 1 \
                         }}}{1}{0}}
      server_set_id = $auth2
      server_advertise_condition = ${if or{\
        {!eq{$tls_cipher}{}}\
        {match_ip {$sender_host_address}{@[]}}\
        {match_ip {$sender_host_address}{192.168.1.1/24}}\
        }\

A different option is to use a dedicated port, first open an additional port (e.g. 8825):

    daemon_smtp_ports = 25 : 587 : 8825


and then use this authenticator:

    plain_virtual_exim:
        driver = plaintext
        public_name = PLAIN
        server_condition = ${if crypteq{$auth3}{${lookup mysql{ \
                           SELECT crypt FROM users \
                           WHERE username = '${quote_mysql:$auth2}' \
                             AND enabled = 1 \
                           }}}{1}{0}}
        server_set_id = $auth2
        server_advertise_condition = ${if or{\
          {!eq{$tls_cipher}{}}\
          {match_ip {$sender_host_address}{@[]}}\
          {eq{$received_port}{8825}}\
          }\
          {*}{}}