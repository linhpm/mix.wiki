# which mail server is running on my linux box
https://serverfault.com/questions/100730/identifying-which-mta-is-running
##  sudo lsof -i :25   
 COMMAND  PID USER   FD   TYPE DEVICE SIZE NODE NAME
 master  5664 root   12u  IPv4  13732       TCP *:smtp (LISTEN)
Then find out what that process is:

##  # ps p 5664 
 PID TTY      STAT   TIME COMMAND 
 5664 ?        Ss     0:12 /usr/lib/postfix/master 
And I'm running postfix. For sendmail, it looks like this:  

##  # lsof -i :25 
 COMMAND   PID USER   FD   TYPE DEVICE SIZE NODE NAME 
 sendmail 3445 root    4u  IPv4  12922       TCP localhost.localdomain:smtp (LISTEN) 

# Setting up sendmail 
https://sachinsharm.wordpress.com/2013/08/19/setting-up-sendmail-on-centosrhel-6-3/ 
or https://docs-old.fedoraproject.org/en-US/Fedora/15/html/Deployment_Guide/s2-email-mta-sendmail.html 
 
# Duplicate domain name in DNS query  
https://unix.stackexchange.com/questions/422559/duplicate-domain-name-in-dns-query 
vi man resolv.conf 

https://tools.ietf.org/html/rfc822#section-6.1