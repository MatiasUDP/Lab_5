FROM ubuntu:22.10

ENV DEBIAN_FRONTEND=noninteractive

# Repos antiguos
RUN printf "deb http://old-releases.ubuntu.com/ubuntu/ kinetic main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ kinetic-updates main universe restricted multiverse\n\
deb http://old-releases.ubuntu.com/ubuntu/ kinetic-security main universe restricted multiverse\n" \
> /etc/apt/sources.list

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        openssh-server && \
    mkdir -p /var/run/sshd && \
    rm -rf /var/lib/apt/lists/*

# --- Reducir KEXINIT ---
RUN printf "\
Port 22\n\
Protocol 2\n\
# SOLO UN ALGORITMO DE INTERCAMBIO DE CLAVES\n\
KexAlgorithms curve25519-sha256\n\
# SOLO UN ALGORITMO DE HOST KEY\n\
HostKeyAlgorithms ssh-ed25519\n\
# SOLO UN CIPHER\n\
Ciphers aes128-ctr\n\
# SOLO UN MAC\n\
MACs hmac-sha2-256\n\
# SIN COMPRESIÓN\n\
Compression no\n\
" > /etc/ssh/sshd_config

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]
