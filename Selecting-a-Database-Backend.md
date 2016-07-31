Nimbits ships with an embedded H2 database. When it's time to scale up, you can change the system to point to a backend like mySQL.



## Migrating to MySQL

### Configure Database

* create a new schema called `nimbits`: ```CREATE SCHEMA 'nimbits' ;```

### Configure Nimbits

edit the file: [persistence.xml](https://github.com/bsautner/com.nimbits/blob/master/nimbits_server/src/main/resources/META-INF/persistence.xml)

Comment out the H2 Database entry and uncomment the database of your choice.  You will need to modify the connection url, user name and password.

Locate the file [applicationContext](https://github.com/bsautner/com.nimbits/blob/master/nimbits_server/src/main/webapp/WEB-INF/applicationContext.xml) and edit the `LocalPersistenceManagerFactoryBean` with the same connection info as above.

Lastly, edit the [pom.xml](https://github.com/bsautner/com.nimbits/blob/master/nimbits_server/pom.xml) and edit the file to replace the database driver with the driver of your choice.