### Cleaning up your datastore

A Data Point can be configured with an `expire` field which is a whole, positive number of how may **days** old a value can be before it's considered expired. This has two outcomes: 

* Incoming values will be ignored if their timestamp is older than the expire data. This is useful when only recent data matters to you but your clients may upload old, stale data. Any POST To the API with a timestamp older than the expiration date will be ignored and not saved or trigger an event. This is calculated using this formula: 

`value timestamp <= current system time - (expire days * 86400000)'

 1 day = 86400000 ms.

* You can purge your database of old data using this setting. 

In the past, we had cron jobs that would purge data automatically, but we understand that this process can use a lot of CPU time, or you may have HIPAA, or other Government regulations on how to treat expired data. Further, on some large scale distributed systems, it may be more cost effective to not delete data, as the storage space may be trivial compared to the cost of running daily purges. 

We leave it up to you to decide when and how to delete your expired data.  This handy SQL Statement will do it for you:

```DELETE v.* FROM nimbits.VALUESTORE v, nimbits.POINTENTITY p
INNER JOIN nimbits.VALUESTORE on nimbits.VALUESTORE.ENTITYID = p.ID
WHERE v.TIMESTAMP < (UNIX_TIMESTAMP() - (p.EXPIRE * 86400000));```

Depending on your system, your DBA may want to vacuum indexes, or run this in store procedure.  You can run this in a cron job or any other way that works for you.  Some users will specify point ids or other criteria to make this process more or less fragmented.
