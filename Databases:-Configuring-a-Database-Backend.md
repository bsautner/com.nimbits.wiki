Nimbits ships with an embedded H2 database. When it's time to scale up, you can change the system to point to a backend like mySQL. A more detailed mySQL Setup can be found [here](https://github.com/bsautner/com.nimbits/wiki/mySQL-Database-usage).



## Migrating to MySQL

### Configure Database

* create a new schema called `nimbits`: ```CREATE SCHEMA 'nimbits' ;```

### Configure Nimbits

* Edit [persistence.xml](https://github.com/bsautner/com.nimbits/blob/master/nimbits_server/src/main/resources/META-INF/persistence.xml)

Comment out the H2 Database entry and uncomment the database of your choice.  You will need to modify the connection url, user name and password.

* Edit [applicationContext](https://github.com/bsautner/com.nimbits/blob/master/nimbits_server/src/main/webapp/WEB-INF/applicationContext.xml) 

Change the `LocalPersistenceManagerFactoryBean` with the same connection info as above.

* Edit [pom.xml](https://github.com/bsautner/com.nimbits/blob/master/nimbits_server/pom.xml)   replace the 

Database driver with the driver of your choice.