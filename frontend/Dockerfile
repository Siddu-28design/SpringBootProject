#FROM openjdk:8
#WORKDIR /app
#run mkdir -p src/main/webapp/resources target
#COPY src/main/webapp/* /app/src/main/webapp/
#COPY target/frontend-1.0-RELEASE.jar /app/target/frontend.jar
#CMD java -Dapi.host.baseurl=${BACKEND} -jar target/frontend.jar

# frontend/Dockerfile
#FROM openjdk:8
#WORKDIR /app
#COPY src/main/webapp/* /app/src/main/webapp/
#COPY target/frontend-1.0-RELEASE.jar /app/target/frontend.jar
#Set backend URL environment variable
#ENV BACKEND=http://backend:8086
#EXPOSE 8085
#ENTRYPOINT ["java", "-Dapi.host.baseurl=${BACKEND}", "-jar", "target/frontend.jar"]

FROM openjdk:8
WORKDIR /app

# Copy web resources and JAR
COPY src/main/webapp/ src/main/webapp/
COPY target/frontend-1.0-RELEASE.jar target/frontend.jar

# Expose frontend port
EXPOSE 8085

# Pass backend URL via environment variable
ENV BACKEND_API_URL=http://backend-service:8086

ENTRYPOINT ["sh", "-c", "java -Dapi.host.baseurl=$BACKEND_API_URL -jar target/frontend.jar"]
