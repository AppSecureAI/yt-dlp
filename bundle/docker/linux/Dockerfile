ARG BUILDIMAGE=ghcr.io/yt-dlp/manylinux2014_x86_64-shared:latest
ARG VERIFYIMAGE=alpine:3.22


FROM $BUILDIMAGE AS build

RUN useradd -m -u 1000 -s /bin/sh builduser
WORKDIR /yt-dlp
COPY build.sh /build.sh
RUN chown builduser:builduser /yt-dlp /build.sh
USER builduser
ENTRYPOINT ["/build.sh"]


FROM $VERIFYIMAGE AS verify

RUN adduser -D -u 1000 verifyuser
WORKDIR /testing
COPY verify.sh /verify.sh
RUN chown verifyuser:verifyuser /testing /verify.sh
USER verifyuser
ENTRYPOINT ["/verify.sh"]
