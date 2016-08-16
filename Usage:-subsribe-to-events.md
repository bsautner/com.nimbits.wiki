 
Subscribe to events by right clicking on a data point. You can then get alerts and notifications when events take place with that point. Create a subscription by right clicking on a point in the web console.

Subscriptions work by processing rules the follow the logic: "When this happens do that."

![subscribe](https://s3.amazonaws.com/com.nimbits.bucket/images/flows/flow_schedule.png)
#### Examples:

- When a new value is high (based on alert settings) send me an email
- When a point has not received a new value in a set amount of time, instant message me.
- When a new value is much higher than the last value (Delta Alert) push to a connected Arduino in real time (with web sockets)