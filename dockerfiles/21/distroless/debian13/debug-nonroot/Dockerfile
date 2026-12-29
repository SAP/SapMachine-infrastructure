FROM gcr.io/distroless/java-base-debian13:debug-nonroot AS distroless

FROM ubuntu:24.04 AS builder

RUN apt-get update && apt-get -y --no-install-recommends install ca-certificates wget

RUN dpkgArch="$(dpkg --print-architecture)"; \
    case "${dpkgArch}" in \
		'amd64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-21.0.13.1/sapmachine-jdk-21.0.13.1_linux-x64_bin.tar.gz'; \
			sha256='bab2aa98d3f4ca15646a2ee0923b12b9b129e753dfd83c821f972f65a6e2c66c'; \
			;; \
		'arm64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-21.0.13.1/sapmachine-jdk-21.0.13.1_linux-aarch64_bin.tar.gz'; \
			sha256='4ff18d27c1d02416e7e11ced1bc3432867b11eca74edd8bf9f26463428cb69f2'; \
			;; \
		'ppc64el') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-21.0.13.1/sapmachine-jdk-21.0.13.1_linux-ppc64le_bin.tar.gz'; \
			sha256='ba352b409bc66f3b59cf59b99cc1210e7e12d25b9141bf8a8b8cc27ea71cb4fc'; \
			;; \
		*) echo >&2 "error: unsupported architecture '$dpkgArch'"; exit 1 ;; \
	esac; \
    wget -O sapmachine.tar.gz "$url" --progress=dot:giga && \
    echo "${sha256}  sapmachine.tar.gz" | sha256sum -c -

COPY --from=distroless / /distroless

RUN tar xzf sapmachine.tar.gz && \
    mkdir -p /distroless/usr/lib/jvm /distroless/usr/bin && \
    mv sapmachine-jdk-21.0.13.1 /distroless/usr/lib/jvm/sapmachine-21 && \
    ln -sf /usr/lib/jvm/sapmachine-21/bin/java /distroless/usr/bin/java

FROM scratch
COPY --from=builder /distroless /

ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/busybox
ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
ENV LANG=C.UTF-8
ENV JAVA_VERSION=21.0.13.1
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21

# FROM scratch does not inherit the distroless image config, so re-apply its nonroot user
USER 65532:65532

ENTRYPOINT [ "/usr/bin/java", "-jar" ]
