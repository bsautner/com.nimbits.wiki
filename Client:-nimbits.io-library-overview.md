### nimbits.io java client

[JAVADOC](https://s3.amazonaws.com/com.nimbits.javadocs/nimbits.io/apidocs/index.html)

Every aspect of a nimbits server instance or cluster can be automated using a java client we provide.  You can add the client to a java bases client, server or android project by including our artifact in your gradle or maven configuration and it's available in the [BINTRAY](https://bintray.com/bsautner/nimbits/com.nimbits.io)

See [BINTRAY](https://bintray.com/bsautner/nimbits/com.nimbits.io) for the correct version number.

**Maven**

```
<dependency>
  <groupId>com.nimbits</groupId>
  <artifactId>nimbits_io</artifactId>
  <version>XXXX</version>
  <type>pom</type>
</dependency>
```

**Gradle**
`compile 'com.nimbits:nimbits_io:XXXX'`

After you setup your instance and login for the first time (the first user to login to the server is set as the system admin) you can code against your API by creating an instance of the nimbits client thusly:

```
Nimbits nimbits = new Nimbits.Builder()
                      .email("test@example.com")
                      .token("password")
                      .instance("http://localhost:8080/nimbits")
                      .create();
```

With that object, you can do things like create data points, download data series, or any other operation.  For a complete list, see the [java doc for this class](https://s3.amazonaws.com/com.nimbits.javadocs/nimbits.io/apidocs/com/nimbits/client/io/Nimbits.html).