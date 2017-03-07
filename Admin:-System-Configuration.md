### Configuring Your Nimbits Instance

You can customize how your nimbits instance behaves by editing the file: [application.properties](https://github.com/bsautner/com.nimbits/blob/master/nimbits_server/src/main/resources/application.properties)


Nimbits Server has a heartbeat task that runs in the background on the server and does various work including: 

* Sending out idle alerts
* Deleting expired data
* Optimizing stored data

You can configure how often this runs based on your needs by editing this file: [nimbits_server/src/main/webapp/WEB-INF/applicationContext.xml](https://github.com/bsautner/com.nimbits/blob/master/nimbits_server/src/main/webapp/WEB-INF/applicationContext.xml)

```
<task:scheduled-tasks scheduler="myScheduler">
        <task:scheduled ref="systemTaskExecutor" method="heartbeat" fixed-delay="60000"/>
       </task:scheduled-tasks>
<task:scheduler id="myScheduler" pool-size="10"/>
```