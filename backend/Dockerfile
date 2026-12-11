# Build with Java 17 and Maven Wrapper
FROM eclipse-temurin:17-jdk AS build
WORKDIR /app
COPY . .
RUN chmod +x mvnw && ./mvnw -B clean package -DskipTests

# Run on a lightweight Java 17 image
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/target/pharmagrid-0.0.1-SNAPSHOT.jar app.jar
ENV PORT=8081
EXPOSE 8081
ENTRYPOINT ["sh", "-c", "java -Dserver.port=${PORT:-8081} -jar app.jar"]
