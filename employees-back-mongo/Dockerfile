### STAGE 1: Build ###
FROM quay.io/snowdrop/maven-openjdk11 as build                         
RUN mkdir -p /app
WORKDIR /app
 
COPY pom.xml .
COPY src ./src 

RUN mvn clean install package


### STAGE 2: RUN ###

FROM openjdk:8-jdk-alpine

COPY --from=build /app/target/*.jar app.jar

ENTRYPOINT ["java","-jar", "/app.jar"]
