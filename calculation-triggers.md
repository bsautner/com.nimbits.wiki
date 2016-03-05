### Calculation Engine
When a DataPoint is written to with a new value, the event of recording a value can trigger a calculation. The server will inject the current values of data points into the formula, execute it and then store the result in a target point.

![calc flow](https://s3.amazonaws.com/com.nimbits.bucket/images/flows/flow_calcs.png)

The formulas basic arithmetic will be executed and the resulting value will be recorded into the target point â€“ all compression, alerts and other functionality will then be applied to the new value as if it was a newly recorded value.

#### Example

To setup a calculation you need to create at least two DataPoint channels in Nimbits. A trigger point will trigger the calculation to be processed and the target point receives the result of the calculation. You can also setup up to three parameter points. They will have their current values inserted into the calculation at variables x, y and z. Typically, the trigger point is also the x variable, causing the current value of the trigger (the newly recorded value) to be inserted into a formula and recorded to the target point.

After creating your data points right click on the trigger point. You do not have to do anything to the target point. Select Calculation from the menu.

Here, you can select the target point and points that should be the x, y and z values in the formula if you need them. Again, typically the target point is used as an x variable in the formula. Nimbits will replace the x, y and z with the current value of the corresponding point's.

Enter a formula, ensuring the x, y and z are lower case. Click test to ensure everything is working.

Supported symbols are: , +, -, , /, ^, %, cos, sin, tan, acos, asin, atan, sqrt, sqr, log abs, neg x + y | add the points stored in the x and y settings together and recorded the result in the target sqrt(x) | Take the square root of x and store in the target.