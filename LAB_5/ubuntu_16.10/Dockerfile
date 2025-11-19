FROM ubuntu:16.10

ENV DEBIAN_FRONTEND=noninteractive

RUN printf "deb http://old-releases.ubuntu.com/ubuntu/ yakkety main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ yakkety-updates main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ yakkety-security main universe restricted multiverse\n" \
> /etc/apt/sources.list

RUN apt-get update && \
    apt-get install -y --no-install-recommends openssh-client && \
    rm -rf /var/lib/apt/lists/*

CMD ["/bin/bash"]



