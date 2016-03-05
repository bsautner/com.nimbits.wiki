Right click on a point to create a summary trigger. When the target data point is written to, 
the trigger fires and will compute statistics like an average, standard deviation, min, max, 
mean etc and record the result in a target data point. 

Note that you have to write a value to the target point for this trigger to run, 
so this works best with a point that receives data in a regular basis.

![summary](https://s3.amazonaws.com/com.nimbits.bucket/images/flows/flow_summary.png)