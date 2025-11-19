FROM ubuntu:20.10

ENV DEBIAN_FRONTEND=noninteractive

RUN printf "deb http://old-releases.ubuntu.com/ubuntu/ groovy main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ groovy-updates main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ groovy-security main universe restricted multiverse\n" \
> /etc/apt/sources.list

RUN apt-get update && \
    apt-get install -y --no-install-recommends openssh-client && \
    rm -rf /var/lib/apt/lists/*

CMD ["/bin/bash"]


