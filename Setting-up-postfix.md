# required steps
- configure reverse proxy
- configure spf record
- configure dmarc record
- configure dkim record

## spf
```
v=spf1 a mx a:mail.example.com include:_spf.google.com -all
```
## dmarc
```
TXT record for _dmarc.example.com
v=DMARC1; p=reject; pct=100; aspf=s;"
```
## dkim
```
sudo apt-get install opendkim opendkim-tools
MYDOMAIN=example.com
mkdir -p /etc/mail/dkim-keys/$MYDOMAIN
cd /etc/mail/dkim-keys/$MYDOMAIN
opendkim-genkey -t -s mail -d $MYDOMAIN
```
```
# /etc/dkim/dkim.key
*@example.com:example.com:/etc/mail/dkim-keys/example.com/mail.private
```
```
#/etc/opendkim.conf
Domain             example.com
KeyFile            /etc/mail/dkim-keys/example.com/mail.private
Selector           mail
Socket            inet:8892@localhost
```

Edit opendkim.service and remove the configured unix port from the commandline

```
#/etc/postfix/main.cf
milter_default_action = accept
milter_protocol = 2
smtpd_milters = inet:localhost:8892
non_smtpd_milters = inet:localhost:8892
```

- Configure dns with TXT record from `/etc/mail/dkim-keys/example.com/mail.txt`
- restart opendkim
- restart postfix
- verify dkim:
```
opendkim-tester -d example.com -s mail
```
- send an e-mail and verify that it arrives and read through the raw mail to see that the spf record is passed and the DKIM signature
- trouble shoot using [[https://toolbox.googleapps.com/apps/checkmx/]] and [[https://vamsoft.com/support/tools/spf-policy-tester]]
- verify the various dns changes using dig, eg. `dig txt _dmarc.example.com @8.8.8.8`

