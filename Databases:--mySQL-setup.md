This is the process for using mySQL with nimbits.

The default db user name and password is root / nimbits - if you want to change these you need to edit two xml files: 

* [applicationContext.xml](https://github.com/bsautner/com.nimbits/tree/master/nimbits_server/nimbits_server/src/main/webapp/WEB-INF/applicationContext.xml)
*  [persistence.xml](https://github.com/bsautner/com.nimbits/tree/master/nimbits_server/src/main/resources/META-INF/persistence.xml)

As one is used during the build process and the other during runtime.

* [Download](http://dev.mysql.com/) mySQL Community Edition and install.  It will most likley give you a temporary root password during the install which you should copy. 

* Install mySQL Workbench, a free download from the same site. 

* Start mySQL Server - on a mac, you can do this in the preferences or use the scripts in the mysql installation folder bin.

* Use mySQL Workbench to connect to your localhost and follow the prompts to reset the root password. This tutorial uses _password_ as the password and we connect as root, but do consider a more secure production environment!

