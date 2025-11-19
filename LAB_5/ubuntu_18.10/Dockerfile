FROM ubuntu:18.10

ENV DEBIAN_FRONTEND=noninteractive

RUN printf "deb http://old-releases.ubuntu.com/ubuntu/ cosmic main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ cosmic-updates main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ cosmic-security main universe restricted multiverse\n" \
> /etc/apt/sources.list

RUN apt-get update && \
    apt-get install -y --no-install-recommends openssh-client && \
    rm -rf /var/lib/apt/lists/*

CMD ["/bin/bash"]

