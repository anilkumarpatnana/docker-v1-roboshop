FROM almalinux
RUN dnf install -y nginx && dnf clean all
ENTRYPOINT ["nginx", "-g", "daemon off;"]
