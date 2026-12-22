FROM alpine:3.14

RUN  apk add  nginx

RUN rm -rf /var/www/localhost/htdocs/*

COPY . /var/www/localhost/htdocs/

CMD ["nginx" , "-g" , "daemon off;"]

