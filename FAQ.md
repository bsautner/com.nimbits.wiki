* I cloned the repo and it won't compile!

There are a few things you can try here.  First, each component should compile independently, so instead of trying to build everything, ```cd nimbits.io``` and do a ```mvn clean install```  do this for each child folder.  

It's possible that integration tests are being fired off, which require (for now) a locally running instance of nimbits.  Try skipping tests by running ```mvn clean install -Dmaven.test.skip=true```