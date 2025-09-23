FROM openjdk:17-jdk-slim
ADD target/flight-0.0.1-SNAPSHOT.jar flightservice-0.0.1-SNAPSHOT.jar
ENTRYPOINT [ "java","-jar","flightservice-0.0.1-SNAPSHOT.jar" ]