FROM maven:3.9-eclipse-temurin-11 AS build
WORKDIR /app
COPY . .
RUN mvn clean install
RUN ls -l /app/target
#----seconde stage --------------
FROM tomcat:9.0.112-jdk11
COPY --from=build /app/target/*.war /usr/local/tomcat/webapps
EXPOSE 8080
