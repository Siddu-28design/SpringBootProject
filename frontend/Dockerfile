FROM openjdk:8
WORKDIR /app

# Create directory structure
RUN mkdir -p src/main/webapp/resources target

# Copy files
COPY src/main/webapp/* /app/src/main/webapp/
COPY target/frontend-1.0-RELEASE.jar /app/target/frontend.jar

# Set the environment variable that matches what your Spring app expects
ENV API_HOST_BASEURL=http://backend-service:8086

# Use the environment variable in the Java command
CMD java -Dapi.host.baseurl=${API_HOST_BASEURL} -jar target/frontend.jar