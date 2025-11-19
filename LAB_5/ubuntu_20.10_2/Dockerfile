FROM ubuntu:20.10

ENV DEBIAN_FRONTEND=noninteractive

RUN printf "deb http://old-releases.ubuntu.com/ubuntu/ groovy main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ groovy-updates main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ groovy-security main universe restricted multiverse\n" \
> /etc/apt/sources.list

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        openssh-client \
        build-essential \
        zlib1g-dev \
        libssl-dev \
        wget && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN wget --no-check-certificate https://cdn.openbsd.org/pub/OpenBSD/OpenSSH/portable/openssh-8.3p1.tar.gz && \
    tar -xvzf openssh-8.3p1.tar.gz && \
    rm openssh-8.3p1.tar.gz

RUN cd openssh-8.3p1 && \
    sed -i 's/^#define SSH_VERSION.*/#define SSH_VERSION "OpenSSH_?"/' version.h && \
    ./configure && \
    make ssh && \
    make install

CMD ["/bin/bash"]







