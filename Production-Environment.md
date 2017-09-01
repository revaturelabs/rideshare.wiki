**Cloud Deployment**

Training Wheels is hosted in the Cloud using Amazon Web Services (AWS). Currently, the production environment includes the following resources:

**Jenkins**

Jenkins is an open source tool designed to achieve continuous integration and continuous deployment. 
During the second iteration Jenkins has been configured by using multiple Scripts to replace plugins and control flow of build and connections between NodeJS and Spring Boot.

**NodeJS**

Currently there are two scrips to be ran post building with Jenkins the first time. 
setup.sh - Installs working version of NPM to be used by the workspace.
build.sh 2.0 - This script has to be ran before Jenkins builds the .jar that will be used. This creates the *.bundle.js file and implements it to the project.

**SpringBoot**

Web Application is creating a .jar file that will be copy an instance of Tomcat to launch. This command can be used locally to test the build as such: "java -jar {RELATIVEWORKSPACEBUILD}/target/rideshare.jar" This will launch a Tomcat instance on the specified port inside of Application.Properties.

**SonarQube**

**EC2**

EC2 must have a SWAPFILE created.
  To check if swap is active the bash command is "free -m"
  Normally EC2's do not come with a swap. Depending on the AMI used different steps are taken to create it.
    Currently working configuration is 1G swap.


[INFO+SPECS HERE]

**RDS**

[INFO+SPECS HERE]