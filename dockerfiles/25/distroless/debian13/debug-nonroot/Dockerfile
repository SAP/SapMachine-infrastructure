FROM gcr.io/distroless/java-base-debian13:debug-nonroot AS distroless

FROM ubuntu:24.04 AS builder

RUN apt-get update && apt-get -y --no-install-recommends install ca-certificates wget

RUN dpkgArch="$(dpkg --print-architecture)"; \
    case "${dpkgArch}" in \
		'amd64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-25.0.5.1/sapmachine-jdk-25.0.5.1_linux-x64_bin.tar.gz'; \
			sha256='593b18e08e9a472e109aa3ce6cc7a90bc85ec0eff7e4905c26ae6e9720da9798'; \
			;; \
		'arm64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-25.0.5.1/sapmachine-jdk-25.0.5.1_linux-aarch64_bin.tar.gz'; \
			sha256='4b15e9fca0ddc38696a63609ef027e58284989c8403a32f200cde783d6877ca8'; \
			;; \
		'ppc64el') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-25.0.5.1/sapmachine-jdk-25.0.5.1_linux-ppc64le_bin.tar.gz'; \
			sha256='03aa670da609cdf251fa429ca2414f0fc1631aa77cadcaddf7085d6978e54870'; \
			;; \
		*) echo >&2 "error: unsupported architecture '$dpkgArch'"; exit 1 ;; \
	esac; \
    wget -O sapmachine.tar.gz "$url" --progress=dot:giga && \
    echo "${sha256}  sapmachine.tar.gz" | sha256sum -c -

COPY --from=distroless / /distroless

RUN tar xzf sapmachine.tar.gz && \
    mkdir -p /distroless/usr/lib/jvm /distroless/usr/bin && \
    mv sapmachine-jdk-25.0.5.1 /distroless/usr/lib/jvm/sapmachine-25 && \
    ln -sf /usr/lib/jvm/sapmachine-25/bin/java /distroless/usr/bin/java

FROM scratch
COPY --from=builder /distroless /

ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/busybox
ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
ENV LANG=C.UTF-8
ENV JAVA_VERSION=25.0.5.1
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25

# FROM scratch does not inherit the distroless image config, so re-apply its nonroot user
USER 65532:65532

ENTRYPOINT [ "/usr/bin/java", "-jar" ]
