This is for documentation purposes. 

At 11.2.2021 this Dockerfile built gStore successfully. It was not tested if the generated executable work.

```
FROM ubuntu:groovy
ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get -qq update && \
    apt-get -qq install -y make cmake uuid-dev git openjdk-11-jdk gcc g++ pkg-config

# packages requried by gStore
RUN apt-get -qq install -y libreadline-dev libcurl4-openssl-dev
RUN apt-get -qq install -y libboost-dev libboost-thread-dev libboost-filesystem-dev libboost-system-dev libboost-regex-dev

WORKDIR /
RUN git clone --depth 1  --quiet --branch 0.9 https://github.com/pkumod/gStore.git
WORKDIR /gStore
# c3b117140566dc1dfb3c0a771a7967641940addc latest commit on 11.2.2021 on branch 0.9
RUN git checkout c3b117140566dc1dfb3c0a771a7967641940addc

RUN make -j pre
RUN make -j bin/ghttp bin/ginit bin/gbuild
```