## HowTo

### Step 1

In `DAMP/apache2-event/usr/local/apache2/conf/httpd.conf`, enable module mod_remoteip by uncommenting this line(about line 141):

```
LoadModule remoteip_module modules/mod_remoteip.so
```

### Step 2

In `log_config_module` part(about line 333), add these line after `LogFormat`
```
    <IfModule mod_remoteip>
      LogFormat "%a %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
    </IfModule>
```

### Step 3
Add `RemoteIPHeader CF-Connecting-IP` in each virtualhost's configuration files, like this:
```
<VirtualHost 0.0.0.0:80>
    ServerName damp.test

    ServerAdmin damp
    DocumentRoot /var/www/html/001-damp.test/

    ErrorLog /var/log/apache2/001-damp.test_error.log
    CustomLog /var/log/apache2/001-damp.test_access.log combined
    RemoteIPHeader CF-Connecting-IP

</VirtualHost>

<VirtualHost 0.0.0.0:443>
    SSLEngine on
    SSLCertificateFile          /usr/local/apache2/sites-conf/001-damp.test/damp.test.pem
    SSLCertificateKeyFile       /usr/local/apache2/sites-conf/001-damp.test/damp.test-key.pem

    SSLProtocol all -SSLv2 -SSLv3
    SSLHonorCipherOrder on
    SSLCipherSuite "EECDH+ECDSA+AESGCM EECDH+aRSA+AESGCM EECDH+ECDSA+SHA384 EECDH+ECDSA+SHA256 EECDH+aRSA+SHA384 EECDH+aRSA+SHA256 EECDH+aRSA+RC4 EECDH EDH+aRSA RC4 !aNULL !eNULL !LOW !3DES !MD5 !EXP !PSK !SRP !DSS !RC4"

    ServerName damp.test
    ServerAdmin damp
    DocumentRoot /var/www/html/001-damp.test/

    ErrorLog /var/log/apache2/001-damp.test_error.log
    CustomLog /var/log/apache2/001-damp.test_access.log combined
    RemoteIPHeader CF-Connecting-IP

</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```

### Step 4
Define trusted proxy addresses by creating `DAMP/apache2-event/usr/local/apache2/conf/remoteip.conf` by entering the following code and [Cloudflare IPs](https://www.cloudflare.com/ips/):
```
RemoteIPHeader CF-Connecting-IP
RemoteIPTrustedProxy 173.245.48.0/20
RemoteIPTrustedProxy 103.21.244.0/22
RemoteIPTrustedProxy 103.22.200.0/22
RemoteIPTrustedProxy 103.31.4.0/22
RemoteIPTrustedProxy 141.101.64.0/18
RemoteIPTrustedProxy 108.162.192.0/18
RemoteIPTrustedProxy 190.93.240.0/20
RemoteIPTrustedProxy 188.114.96.0/20
RemoteIPTrustedProxy 197.234.240.0/22
RemoteIPTrustedProxy 198.41.128.0/17
RemoteIPTrustedProxy 162.158.0.0/15
RemoteIPTrustedProxy 104.16.0.0/12
RemoteIPTrustedProxy 172.64.0.0/13
RemoteIPTrustedProxy 131.0.72.0/22
RemoteIPTrustedProxy 2400:cb00::/32
RemoteIPTrustedProxy 2606:4700::/32
RemoteIPTrustedProxy 2803:f800::/32
RemoteIPTrustedProxy 2405:b500::/32
RemoteIPTrustedProxy 2405:8100::/32
RemoteIPTrustedProxy 2a06:98c0::/29
RemoteIPTrustedProxy 2c0f:f248::/32
```
### Step 5
Restart DAMP by: 
```
docker-compose down && docker-compose up --force-recreate --build -d
```

Check logs to see if Cloudflare's IPs are replaced to original visitor IPs.

## Reference

<https://support.cloudflare.com/hc/en-us/articles/360029696071>