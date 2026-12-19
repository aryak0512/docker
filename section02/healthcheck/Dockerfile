FROM ubuntu:latest

RUN apt-get update

RUN apt-get install nginx curl -y

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

HEALTHCHECK CMD curl -fsS http://localhost/ || exit 1