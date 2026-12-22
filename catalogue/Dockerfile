FROM node:24-alpine

WORKDIR  /app

ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/catalogue-v4.zip .

RUN unzip catalogue-v4.zip && rm -f catalogue-v4.zip && npm install

ENV MONGO_URL="mongodb://mongodb:27017/catalogue"

RUN addgroup -S roboshop && adduser -S roboshop -G roboshop

USER roboshop

EXPOSE 8080

CMD ["node", "server.js"]




