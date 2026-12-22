FROM python:3.14-alpine
WORKDIR /app
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/payment-v4.zip .
RUN apk add --no-cache unzip && unzip payment-v4.zip && rm -f payment-v4.zip && pip install --no-cache-dir  -r requirements.txt && addgroup -S roboshop && adduser -S -s /sbin/nologin -G roboshop roboshop && chown -R roboshop:roboshop /app
USER roboshop
ENV CART_HOST=cart \
    CART_PORT=8080 \
    USER_HOST=user \
    USER_PORT=8080 \
    AMQP_HOST=rabbitmq \
    AMQP_USER=roboshop \
    AMQP_PASS=roboshop123
EXPOSE 8080
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]

