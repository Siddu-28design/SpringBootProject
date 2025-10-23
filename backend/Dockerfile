#FROM openjdk:8
#WORKDIR /app
#COPY target/backend-1.0-RELEASE.jar /app/backend.jar
#CMD java -jar backend.jar

# backend/Dockerfile
#FROM openjdk:8
#WORKDIR /app
#COPY target/backend-1.0-RELEASE.jar /app/backend.jar
#EXPOSE 8086
#ENTRYPOINT ["java", "-jar", "backend.jar"]

FROM openjdk:8
WORKDIR /app
COPY target/backend-1.0-RELEASE.jar /app/backend.jar
EXPOSE 8086
ENTRYPOINT ["java", "-jar", "backend.jar"]
