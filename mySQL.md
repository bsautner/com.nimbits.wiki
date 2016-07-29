WIP - mysql migration

## Migrating to MySQL

### Configure Database

* create a new schema called `nimbits`: ```CREATE SCHEMA 'nimbits' ;```

### Configure Nimbits

Locate the file `applicationContext.xml` and edit the `LocalPersistenceManagerFactoryBean` with the following to match your drivers and configuration:

```

    <bean id="pmf" class="org.springframework.orm.jdo.LocalPersistenceManagerFactoryBean">
        <property name="jdoProperties">
            <props>
                <prop key="javax.jdo.PersistenceManagerFactoryClass">
                    org.datanucleus.api.jdo.JDOPersistenceManagerFactory
                </prop>
                <prop key="javax.jdo.option.ConnectionURL">
                    jdbc:mysql://localhost:3306/nimbits
                </prop>
                <prop key="javax.jdo.option.ConnectionUserName">root</prop>
                <prop key="javax.jdo.option.ConnectionPassword">password</prop>
                <prop key="javax.jdo.option.ConnectionDriverName">com.mysql.jdbc.Driver</prop>
                <prop key="org.jpox.autoCreateSchema">true</prop>
                <!--<prop id="datanucleus.schema.autoCreateAll">true</prop>-->
                <prop key="org.jpox.identifier.case">PreserveCase</prop>
                <prop key="datanucleus.autoCreateTables">true</prop>
                <prop key="datanucleus.autoCreateColumns">true</prop>
                <!--<prop id="datanucleus.schema.autoCreateColumns">true</prop>-->
            </props>
        </property>
    </bean>
```