FROM node:24-alpine
WORKDIR /app
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/user-v4.zip .
RUN unzip user-v4.zip && rm -f user-v4.zip && npm install && addgroup -S roboshop && adduser -S -s /sbin/nologin -G roboshop roboshop
USER roboshop
EXPOSE 8080
ENV REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users" 
CMD ["node", "server.js"]

