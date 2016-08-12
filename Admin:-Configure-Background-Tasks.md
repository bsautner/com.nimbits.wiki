Nimbits Server has a heartbeat task that runs in the background on the server and does various work including: 

* Sending out idle alerts
* Deleting expired data
* Optimizing stored data

You can configure how often this runs based on your needs by editing this file: 

`<task:scheduled-tasks scheduler="myScheduler">`
        `<task:scheduled ref="systemTaskExecutor" method="heartbeat" fixed-delay="60000"/>`
    `</task:scheduled-tasks>`

    `<task:scheduler id="myScheduler" pool-size="10"/>`