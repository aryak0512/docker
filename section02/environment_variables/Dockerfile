FROM ubuntu:latest

LABEL maintainer="Aryak D"
LABEL team="Engg"

ENV DOMAIN_TO_PING=google.com

RUN apt-get update

RUN apt-get install -y inetutils-ping

CMD ping $DOMAIN_TO_PING

# docker images --filter "label=maintainer=Aryak D"