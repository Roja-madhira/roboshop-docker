FROM maven:3.10.2-eclipse-temurin-25
WORKDIR /app
EXPOSE 8080
COPY pom.xml ./
COPY src ./src
RUN mvn clean package
RUN mv target/shipping.jar shipping.jar
ENV CART_ENDPOINT=cart:8080 \
    DB_HOST=mysql \
    DB_USER=shipping \
    DB_PASSWORD=RoboShop@1
CMD ["java", "-jar", "shipping.jar"]


