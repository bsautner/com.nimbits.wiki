# Server Configuration

## Database 

Nimbits server ships with an embedded [H2 Database](http://www.h2database.com). You can scale this up to any database architecture compatible with 
[Data Nucleus](http://datanucleus.org).  In order to change the target database, edit the file: `/webapp/WEB-INF/applicationContext.xml` and change 
the bean pmf to meet your needs. Consult your database providers documentation for driver classes and requirements.


```
<bean id="pmf" class="org.springframework.orm.jdo.LocalPersistenceManagerFactoryBean">
        <property name="jdoProperties">
            <props>
                <prop key="javax.jdo.PersistenceManagerFactoryClass">
                    org.datanucleus.api.jdo.JDOPersistenceManagerFactory
                </prop>
                <prop key="javax.jdo.option.ConnectionURL">
                    jdbc:h2:./database/db2;MV_STORE=FALSE;MVCC=FALSE;;FILE_LOCK=NO
                </prop>
                <prop key="javax.jdo.option.ConnectionUserName">sa</prop>
                <prop key="javax.jdo.option.ConnectionPassword"></prop>
                <prop key="javax.jdo.option.ConnectionDriverName">org.h2.Driver</prop>
                <prop key="org.jpox.autoCreateSchema">true</prop>        
                <prop key="org.jpox.identifier.case">PreserveCase</prop>
                <prop key="datanucleus.autoCreateTables">true</prop>
                <prop key="datanucleus.autoCreateColumns">true</prop> 
            </props>
        </property>
    </bean>


```

### Database Caching

You can also configure caching levels to meet your needs by configuring the above file with database level caching per this documentation: [http://www.datanucleus.org/products/datanucleus/jdo/cache.html](http://www.datanucleus.org/products/datanucleus/jdo/cache.html)

## File Storage

You can change the directory nimbits stores data files in by using the settings menu in the web console.