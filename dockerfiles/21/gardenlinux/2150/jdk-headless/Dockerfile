FROM ghcr.io/gardenlinux/gardenlinux:2150.19.0

ENV LANG=C.UTF-8
ENV JAVA_VERSION=21.0.13.1
ENV MALLOC_ARENA_MAX=1

RUN apt-get update && \
    apt-get -y --no-install-recommends install wget && \
    wget -qO /usr/share/keyrings/sapmachine.gpg \
      https://dist.sapmachine.io/debian/sapmachine.gpg && \
    echo "f79a0fcba34a4a6101d7acdb75a921437f2da9f811aabc36de7cf17932be810f  /usr/share/keyrings/sapmachine.gpg" | sha256sum -c - && \
    chmod 644 /usr/share/keyrings/sapmachine.gpg && \
    { \
        echo 'Types: deb'; \
        echo 'URIs: https://dist.sapmachine.io/debian'; \
        echo 'Suites: stable'; \
        echo 'Components: main'; \
        echo 'Architectures: amd64 arm64 ppc64el'; \
        echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg'; \
    } > /etc/apt/sources.list.d/sapmachine.sources && \
    apt-get update && \
    apt-get -y --no-install-recommends install sapmachine-21-jdk-headless=21.0.13.1 && \
    apt-get remove -y --purge --autoremove wget && \
    rm -rf /var/lib/apt/lists/* && \
    java -XshowSettings:properties -version

ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21

CMD ["jshell"]
