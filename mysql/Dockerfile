FROM mysql:8.0
EXPOSE 3306
ENV MYSQL_ROOT_PASSWORD=RoboShop@1 \
    MYSQL_DATABASE=cities \
    MYSQL_USER=shipping \
    MYSQL_PASSWORD=RoboShop@1

COPY db/schema.sql /docker-entrypoint-initdb.d/01-schema.sql
COPY db/master-data.sql /docker-entrypoint-initdb.d/02-master-data.sql
