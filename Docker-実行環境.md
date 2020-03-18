### Docker hub
https://hub.docker.com/r/shuto410/jprophet

### Dockerfile
色々雑なので調整したい
```
FROM ubuntu:18.04

MAINTAINER Shuto

ENV USER ubuntu
ENV HOME /home/${USER}

SHELL ["/bin/bash", "-c"]

RUN useradd -m ${USER}

RUN gpasswd -a ${USER} sudo

WORKDIR ${HOME}

RUN apt-get update && \
    apt-get install -y git && \
    apt-get install -y wget && \
    apt-get install -y vim && \
    wget https://download.java.net/java/GA/jdk12.0.2/e482c34c86bd4bf8b56c0b35558996b9/10/GPL/openjdk-12.0.2_linux-x64_bin.tar.gz && \
    tar xvf ./openjdk-12.0.2_linux-x64_bin.tar.gz && \
    mv ./jdk-12.0.2/ /usr/local/ && \
    echo -e "\n# Java configuration" >> .bashrc && \
    echo 'export JAVA_HOME=/usr/local/jdk-12.0.2' >> .bashrc && \
    echo 'export PATH=$PATH:$JAVA_HOME/bin' >> .bashrc && \
    echo $JAVA_HOME && \
    apt-get install -y language-pack-ja && \
    update-locale LANG=ja_JP.UTF-8 && \
    echo 'export LANG=ja_JP.UTF-8' >> .bashrc && \
    source .bashrc

USER ${USER}

RUN git clone https://github.com/posl/jprophet

USER root

RUN apt-get install -y sudo && \
    sed -i -e 's/%sudo.*ALL/%sudo ALL=(ALL:ALL) NOPASSWD:ALL/' /etc/sudoers
```