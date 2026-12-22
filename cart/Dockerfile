FROM node:24-alpine
WORKDIR /app
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/cart-v4.zip .
RUN unzip cart-v4.zip && rm -f cart-v4.zip && npm install && addgroup -S roboshop && adduser -S -s /sbin/nologin -G roboshop roboshop && chown -R  roboshop:roboshop /app
USER roboshop
ENV REDIS_HOST="redis" \
    CATALOGUE_HOST="catalogue" \
    CATALOGUE_PORT=8080
EXPOSE 8080
CMD ["node", "server.js"]


