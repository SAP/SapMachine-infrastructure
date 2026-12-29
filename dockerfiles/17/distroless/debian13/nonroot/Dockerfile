FROM gcr.io/distroless/java-base-debian13:nonroot AS distroless

FROM ubuntu:24.04 AS builder

RUN apt-get update && apt-get -y --no-install-recommends install ca-certificates wget

RUN dpkgArch="$(dpkg --print-architecture)"; \
    case "${dpkgArch}" in \
		'amd64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-17.0.21.1/sapmachine-jre-17.0.21.1_linux-x64_bin.tar.gz'; \
			sha256='99466735546afbcf7aabdea6e2a6b7bcd0a9150f7418babd0d2b73d70a2ef54c'; \
			;; \
		*) echo >&2 "error: unsupported architecture '$dpkgArch'"; exit 1 ;; \
	esac; \
    wget -O sapmachine.tar.gz "$url" --progress=dot:giga && \
    echo "${sha256}  sapmachine.tar.gz" | sha256sum -c -

COPY --from=distroless / /distroless

RUN tar xzf sapmachine.tar.gz && \
    mkdir -p /distroless/usr/lib/jvm /distroless/usr/bin && \
    mv sapmachine-jre-17.0.21.1 /distroless/usr/lib/jvm/sapmachine-17 && \
    ln -sf /usr/lib/jvm/sapmachine-17/bin/java /distroless/usr/bin/java

FROM scratch
COPY --from=builder /distroless /


ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
ENV LANG=C.UTF-8
ENV JAVA_VERSION=17.0.21.1
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-17

# FROM scratch does not inherit the distroless image config, so re-apply its nonroot user
USER 65532:65532

ENTRYPOINT [ "/usr/bin/java", "-jar" ]
