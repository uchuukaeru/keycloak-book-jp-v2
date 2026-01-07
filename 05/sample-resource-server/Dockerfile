FROM openjdk:26-ea-21-jdk-slim

WORKDIR /app
COPY . .

RUN sed -i 's/\r$//' ./mvnw
CMD ["bash", "./mvnw", "spring-boot:run"]