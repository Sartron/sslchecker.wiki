* Standard use of the script, simply used to check for an SSL certificate.

```
[root@server ~]# bash <(curl -s https://raw.githubusercontent.com/Sartron/sslchecker/master/sslcheck.sh) -h google.com
google.com:443 (google.com) - 173.194.210.139
Common Name: *.google.com
Subject Alternative Name(s): 60 Name(s)
Issuer: Google Inc
Expired: False
 Start: Nov 01 2017 09:42:45 AM EDT
 End: Jan 24 2018 08:30:00 AM EST
Fingerprint: B8:22:96:E8:C4:18:AE:0C:68:24:A5:8E:30:60:68:EF:3D:82:D6:95
```

* An example of checking the Subject Alternative Names for an SSL certificate.

```
[root@server ~]# bash <(curl -s https://raw.githubusercontent.com/Sartron/sslchecker/master/sslcheck.sh) -h google.com --san | head -10
google.com:443 (google.com) - 173.194.210.139
Common Name: *.google.com
Subject Alternative Name: 60 Names
 *.google.com
 *.android.com
 *.appengine.google.com
 *.cloud.google.com
 *.db833953.google.cn
 *.g.co
 *.gcp.gvt2.com
```

* How to connect to a host's SMTP port:

```
[root@server ~]# bash <(curl -s https://raw.githubusercontent.com/Sartron/sslchecker/master/sslcheck.sh) -h ${HOSTNAME} -p 25
Unknown protocol received from server.hostname.tld:25! (error 4)
Try specifying a protocol using --protocol.
[root@server ~]# bash <(curl -s https://raw.githubusercontent.com/Sartron/sslchecker/master/sslcheck.sh) -h server.hostname.tld -p 25 --protocol smtp
server.hostname.tld:25 (server.hostname.tld) - 67.23.254.61
Common Name: server.hostname.tld
Subject Alternative Name: 2 Names
Organization: cPanel, Inc.
Expired: False
 Start: Jun 11 2017 08:00:00 PM EDT
 End: Jun 12 2018 07:59:59 PM EDT
Fingerprint: F3:BC:83:9C:B2:5B:14:D7:71:A6:0B:FF:84:8A:7E:C9:3B:FD:00:79
```

* Example of basic looping with the standard input and the script:

```
[root@server ~]# find /var/cpanel/ssl/installed/certs/ -name '*.crt' | while read crtfile; do cat "$crtfile" | bash <(curl -s https://raw.githubusercontent.com/Sartron/sslchecker/master/sslcheck.sh); done
Common Name: domain1.tld
Subject Alternative Name: 6 Names
Organization: cPanel, Inc.
Expired: False
 Start: Jul 28 2017 08:00:00 PM EDT
 End: Oct 27 2017 07:59:59 PM EDT
Fingerprint: B3:F4:7F:6D:AA:5D:1B:2F:C7:8B:C8:38:1C:2B:E1:32:E6:9F:3E:25
Common Name: domain2.tld
Subject Alternative Name: 2 Names
Organization: cPanel, Inc.
Expired: False
 Start: Jul 28 2017 08:00:00 PM EDT
 End: Oct 27 2017 07:59:59 PM EDT
Fingerprint: 2A:99:0F:FA:72:48:A4:5F:7F:89:86:F3:A2:51:AF:32:FD:0C:0C:14
```

* Inputting a certificate in an alternative format.

```
[root@server ~]# bash <(curl -s https://raw.githubusercontent.com/Sartron/sslchecker/master/sslcheck.sh) < ~root/area5.der
Unable to interpret value from stdin. (error 7)
Verify the certificate you are using is valid.
[root@server ~]# bash <(curl -s https://raw.githubusercontent.com/Sartron/sslchecker/master/sslcheck.sh) --format DER < ~root/area5.der
Common Name: domain1.tld
Subject Alternative Name: 6 Names
Organization: cPanel, Inc.
Expired: False
 Start: Jul 28 2017 08:00:00 PM EDT
 End: Oct 27 2017 07:59:59 PM EDT
Fingerprint: 23:C3:DE:20:48:EA:1B:B9:81:DD:05:97:0B:E6:D5:7A:4C:E2:C2:B4
```