#Start with a base imag conntaning java runtime

FROM openjdk:21-jdk-slim

#information around who maintains the image
MAINTAINER mkumar.com


#add aplication jar to image
COPY target/accounts-0.0.1-SNAPSHOT.jar accounts-0.0.1-SNAPSHOT.jar


#execute the application
ENTRYPOINT ["java", "-jar", "accounts-0.0.1-SNAPSHOT.jar" ]