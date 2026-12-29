FROM gcr.io/distroless/java-base-debian13:nonroot AS distroless

FROM ubuntu:24.04 AS builder

RUN apt-get update && apt-get -y --no-install-recommends install ca-certificates wget

RUN dpkgArch="$(dpkg --print-architecture)"; \
    case "${dpkgArch}" in \
		'amd64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-27.0.1.1/sapmachine-jre-27.0.1.1_linux-x64_bin.tar.gz'; \
			sha256='8cad5c1c79bd50e55334759abc60eef22e9fe2128e9cf130c8bba331095a3223'; \
			;; \
		'arm64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-27.0.1.1/sapmachine-jre-27.0.1.1_linux-aarch64_bin.tar.gz'; \
			sha256='2f54ec963bf45f47c41116cfdc32f8199bc68603a53c75ca482ed0aeee9ebb11'; \
			;; \
		'ppc64el') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-27.0.1.1/sapmachine-jre-27.0.1.1_linux-ppc64le_bin.tar.gz'; \
			sha256='881a617f328787cf149dac0a88d0f60e74e8bbcd84eac087cfc4a31c851805da'; \
			;; \
		*) echo >&2 "error: unsupported architecture '$dpkgArch'"; exit 1 ;; \
	esac; \
    wget -O sapmachine.tar.gz "$url" --progress=dot:giga && \
    echo "${sha256}  sapmachine.tar.gz" | sha256sum -c -

COPY --from=distroless / /distroless

RUN tar xzf sapmachine.tar.gz && \
    mkdir -p /distroless/usr/lib/jvm /distroless/usr/bin && \
    mv sapmachine-jre-27.0.1.1 /distroless/usr/lib/jvm/sapmachine-27 && \
    ln -sf /usr/lib/jvm/sapmachine-27/bin/java /distroless/usr/bin/java

FROM scratch
COPY --from=builder /distroless /


ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
ENV LANG=C.UTF-8
ENV JAVA_VERSION=27.0.1.1
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27

# FROM scratch does not inherit the distroless image config, so re-apply its nonroot user
USER 65532:65532

ENTRYPOINT [ "/usr/bin/java", "-jar" ]
