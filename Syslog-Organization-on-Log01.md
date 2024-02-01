It is imperative that you change your default password before turning on SSH.

configure
set system login user vyos authentication plaintext-password password
commit
save
exit
Enable SSH:

configure
set service ssh listen-address 10.0.17.120
commit
save
exit
Add an Admin:

configure
set system login user sarah authentication plaintext-password password
commit
save
Set syslog host:

configure
set system syslog host 172.16.50.5 facility authpriv level info
commit
save
exit