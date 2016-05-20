### I cloned the repo and it won't compile!

There are a few things you can try here.  First, each component should compile independently, so instead of trying to build everything, ```cd nimbits.io``` and do a ```mvn clean install```  do this for each child folder.  

It's possible that integration tests are being fired off, which require (for now) a locally running instance of nimbits.  Try skipping tests by running ```mvn clean install -Dmaven.test.skip=true```

### I'd like access to the nimbits manual please!

A long time ago I started a google doc as a nimbits manual.  Links to that doc are still floating around the internet and i get two or three requests for the now deleted doc a day.  All of the info from that doc are now in this WIKI.

### I'm trying to compile and run nimbits on my Windows ME machine using Java 6 and Eclipse!

Go home, you're drunk. :) Nimbits is written in Java and should run in most environments but we develop on OSX and run the server mainly on debian based linux systems. If you want to run nimbits like we do, use an Ubuntu server or other linux based system and Java 8.