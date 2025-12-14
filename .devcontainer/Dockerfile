FROM ubuntu:22.04

ARG UNAME=devel \
  UID=1000 \
  GNAME=devel \
  GID=1000

ENV DEBIAN_FRONTEND=noninteractive \
  TZ=Asia/Almaty \
  LANG=en_US.UTF-8 \
  LANGUAGE=en_US:en \
  LC_ALL=ru_RU.UTF-8

RUN apt-get update \
  && apt-get install -y sudo locales bash-completion git python3-ipykernel python3-ipywidgets python3-pandas gnuradio python3-ephem


## Locale
RUN locale-gen en_US.UTF-8 \
  && update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8

## create user devel with sudo (and password devel)
RUN groupadd -g $GID $GNAME \
  && useradd --create-home --shell /bin/bash -G sudo -g $GID -u $UID $UNAME \
  && echo "$UNAME:$UNAME" | chpasswd \
  && chown $UNAME:$GNAME /home/$UNAME

USER $UNAME
