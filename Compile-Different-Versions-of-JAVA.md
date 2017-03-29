We target java 8 but you can build the client library yourself using earlier versions of java. 
 
* sudo add-apt-repository ppa:webupd8team/java
* sudo apt-get update
* sudo apt-get install oracle-java6-installer
* sudo apt-get install maven
* sudo apt-get install git
* git clone https://github.com/bsautner/com.nimbits.git
* cd com.nimbits/
* mvn clean package
* cd nimbits_io/
* mvn clean package
* vi pom.xml to target 1.6
* mvn clean compile
* mvn clean compile assembly:single
* java -jar nimbits_io-4.0.4-SNAPSHOT-jar-with-dependencies.jar
* sudo apt-get install oracle-java7-installer
* git reset --hard origin/master
* mvn clean package
 