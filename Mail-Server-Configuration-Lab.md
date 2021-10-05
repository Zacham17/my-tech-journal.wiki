## Brief Summary
* In this lab, I configured a mail server with the postfix mail service.

## Notes/Steps
* I set the hostname and network configuration for the mail01 VM using the nmtui tool
* I edited variables in the postfix main.cf configuration file to work in accordance with my network and domain. The variables that I edited along with example values are:
```
  myhostname = mail.example.com
  mydomain = example.com
  myorigin = $mydomain
  inet_interfaces = all
  mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
  mynetworks = 192.168.0.0/24, 127.0.0.0/8
  home_mailbox = Maildir/
```
* I installed dovecot using the command ```yum install dovecot``` to add POP3 and IMAP to the server.
* I edited variables in the dovecot dovecot.conf configuration file to work in accordance with my network and domain. The variables that I edited along with example values are:
```
protocols = imap imaps pop3 pop3s
mail_location = maildir:~/Maildir
pop3_uidl_format = %08Xu%08Xv
# Required on x86_64 kernels
login_process_size = 64
```
## New Terms
* Postfix is a 
* Dovecot is a 
* I first configure

