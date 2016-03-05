
These are some notes around what i had to do to get tomcat to host things on port 80

ip6 disabled?  cat /proc/sys/net/ipv6/conf/all/disable_ipv6  
create setenv.sh in bin with JAVA_OPTS="-Djava.net.preferIPv4Stack"
/usr/share/tomcat7/bin/setenv.sh


/etc/default/tomcat7

/var/lib/tomcat7/

/etc/tomcat7/

edit /etc/default/tomcat7  set authbind=yest
edit server.xml set 8080 to 80

touch /etc/authbind/byport/80
touch /etc/authbind/byport/443
chmod 0755 /etc/authbind/byport/80
chmod 0755 /etc/authbind/byport/443
chown tomcat7:tomcat7 /etc/authbind/byport/80
chown tomcat7:tomcat7 /etc/authbind/byport/443

Disable system wide ipv6 since authbind does not work with IPv6. Edit /etc/sysctl.conf, add the following line and reboot
net.ipv6.conf.all.disable_ipv6=1