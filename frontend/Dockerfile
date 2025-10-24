FROM openjdk:8
WORKDIR /app

# Copy the built JAR file
COPY target/frontend-1.0-RELEASE.jar /app/frontend.jar

# Expose frontend port
EXPOSE 8085

# Run with backend URL parameter
CMD ["java", "-jar", "/app/frontend.jar", "--server.port=8085"]