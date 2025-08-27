FROM debian:stable

RUN apt-get update

RUN apt-get install -y openssh-server
RUN apt-get install -y rpm
RUN apt-get update && apt-get install avahi-utils -y

#RUN mkdir /var/run/sshd
#RUN chmod 0755 /var/run/sshd

RUN useradd --create-home --shell /bin/bash --groups audio audiouser ## includes 'sudo'
#RUN echo "newpass" | passwd --stdin audiouser
#RUN echo "newpass" | passwd -q audiouser

ARG BINARY_TYPE

ENV PUID ""
ENV PGID ""
ENV AUDIO_GID ""

RUN mkdir -p /app/bin

COPY app/bin/install-dep.sh /app/bin
RUN chmod 755 /app/bin/install-dep.sh
RUN /app/bin/install-dep.sh

COPY app/bin/install-util.sh /app/bin
RUN chmod 755 /app/bin/install-util.sh
RUN /app/bin/install-util.sh

COPY app/bin/install-app.sh /app/bin
RUN chmod 755 /app/bin/install-app.sh
RUN /app/bin/install-app.sh

COPY app/bin/cleanup.sh /app/bin
RUN chmod 755 /app/bin/cleanup.sh
RUN /app/bin/cleanup.sh
RUN apt-get install -y mc curl alsa-utils gcc
COPY app/bin/run.sh /app/bin
RUN chmod 755 /app/bin/run.sh

ENV ACCEPT_EULA "Y"

VOLUME /config

ENTRYPOINT ["/app/bin/run.sh"]
