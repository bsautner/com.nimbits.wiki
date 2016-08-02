
after installing tomcat on port 8080 run this command to route port 80 traffic to it:

iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080