There are several versions of a nimbits.cpp arduino library around but all of these are just helper libs to make working with the nimbits API easier.  You can create entities, record values and download data using the web services on a nimbits server.  

# Examples

Post a random number to Nimbits Server running on Google App Engine using an Arduino MEGA.

* Complete Source:
[https://github.com/bsautner/com.nimbits/blob/master/nimbits_arduino/simple/simple/simple.ino](https://github.com/bsautner/com.nimbits/blob/master/nimbits_arduino/simple/simple/simple.ino)

### Usage

* Login to Nimbits server - this example uses the public nimbits cloud: [nimbits-02.appspot.com](http://nimbits-02.appspot.com)

* Right click on your email account in the upper left corner and select to create a new data point

* in this example, the data point is named "foo"

* right click on the new data point foo and select to add a new read/write key.  In this sample code, we just set the key to the word: "key" but this can be anything you like and should be treated like a password. 

* Download the arduino code above and edit the email address, key and point name if different. Run the example. You may need to refresh your browser to see your new values to display on the web. 



