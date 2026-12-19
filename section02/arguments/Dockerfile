FROM ubuntu:latest

ARG APP_VERSION=1.2.8

RUN touch app-v$APP_VERSION.json /tmp

CMD ["ping" , "google.com"]

# docker build --build-arg APP_VERSION=2.3.2 -t argument_image .