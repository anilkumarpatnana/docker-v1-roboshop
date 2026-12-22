FROM nginx:latest
WORKDIR /usr/share/nginx/html/
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/frontend-v4.zip /tmp/frontend-v4.zip
RUN apt-get update && \
    apt-get install -y --no-install-recommends unzip && \
    rm -rf /var/lib/apt/lists/* && \
    rm -rf /usr/share/nginx/html/* && \
    unzip /tmp/frontend-v4.zip -d /usr/share/nginx/html/ && \
    rm -f /tmp/frontend-v4.zip
COPY roboshop.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
