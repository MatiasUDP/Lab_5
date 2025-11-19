FROM ubuntu:22.10

ENV DEBIAN_FRONTEND=noninteractive

RUN printf "deb http://old-releases.ubuntu.com/ubuntu/ kinetic main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ kinetic-updates main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ kinetic-security main universe restricted multiverse\n" \
> /etc/apt/sources.list

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        openssh-client \
        openssh-server && \
    mkdir -p /var/run/sshd && \
    rm -rf /var/lib/apt/lists/*

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]




