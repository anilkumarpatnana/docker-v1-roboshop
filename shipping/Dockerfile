FROM maven:3.9-eclipse-temurin-25-alpine
WORKDIR /app
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/shipping-v4.zip .
RUN apk add --no-cache unzip &&  unzip shipping-v4.zip && rm -f shipping-v4.zip && mvn clean package && mv target/shipping*.jar shipping.jar &&  addgroup -S roboshop && adduser -S -s /sbin/nologin -G roboshop roboshop && chown -R roboshop:roboshop /app
USER roboshop
EXPOSE 8080
ENV CART_ENDPOINT=cart:8080 \
    DB_HOST=mysql \
    DB_USER=shipping \
    DB_PASSWORD=RoboShop@1
ENTRYPOINT []
CMD ["java", "-jar", "shipping.jar"]

