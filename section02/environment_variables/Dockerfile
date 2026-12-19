FROM ubuntu:latest

ENV DOMAIN_TO_PING=google.com

RUN apt-get update

RUN apt-get install -y inetutils-ping

CMD ping $DOMAIN_TO_PING

# docker build -t env_image .