The first user to login to a new instance, and is therefor the first record in the USERENTITY Database, gets flagged as an administrator of the system. This can be located in the database with a `true` value in the ISADMIN column.  Simply switching that flag to false and true on another record can change the current admin. 


There is very little difference between an admin and a regular user except for accessing the CRUD operations on other users.  They can call delete, create and update methods in the REST API and use the admin methods in the nimbits.io client.