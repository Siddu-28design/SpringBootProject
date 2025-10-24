FROM openjdk:8
WORKDIR /app

# Copy the backend JAR into the image
COPY target/*.jar /app/backend.jar

# Expose backend port
EXPOSE 8086

# Run the backend on port 8086
CMD ["java", "-jar", "/app/backend.jar", "--server.port=8086"]
