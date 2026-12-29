FROM gcr.io/distroless/java-base-debian13:nonroot AS distroless

FROM ubuntu:24.04 AS builder

RUN apt-get update && apt-get -y --no-install-recommends install ca-certificates wget

RUN dpkgArch="$(dpkg --print-architecture)"; \
    case "${dpkgArch}" in \
		'amd64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-21.0.13.1/sapmachine-jre-21.0.13.1_linux-x64_bin.tar.gz'; \
			sha256='6cb4df182dc9efd3cd37722517832e402cd1beed4f7e3d4d9b58abeb3e949ae9'; \
			;; \
		'arm64') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-21.0.13.1/sapmachine-jre-21.0.13.1_linux-aarch64_bin.tar.gz'; \
			sha256='2de384a30fb5735068279e07e349798e82ec2f3f144b28779fa96e7a174b0009'; \
			;; \
		'ppc64el') \
			url='https://github.com/SAP/SapMachine/releases/download/sapmachine-21.0.13.1/sapmachine-jre-21.0.13.1_linux-ppc64le_bin.tar.gz'; \
			sha256='11739818ca32c5672a1fb163f4d366e3741be8007766a6ea1d1390ddce92a223'; \
			;; \
		*) echo >&2 "error: unsupported architecture '$dpkgArch'"; exit 1 ;; \
	esac; \
    wget -O sapmachine.tar.gz "$url" --progress=dot:giga && \
    echo "${sha256}  sapmachine.tar.gz" | sha256sum -c -

COPY --from=distroless / /distroless

RUN tar xzf sapmachine.tar.gz && \
    mkdir -p /distroless/usr/lib/jvm /distroless/usr/bin && \
    mv sapmachine-jre-21.0.13.1 /distroless/usr/lib/jvm/sapmachine-21 && \
    ln -sf /usr/lib/jvm/sapmachine-21/bin/java /distroless/usr/bin/java

FROM scratch
COPY --from=builder /distroless /


ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
ENV LANG=C.UTF-8
ENV JAVA_VERSION=21.0.13.1
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21

# FROM scratch does not inherit the distroless image config, so re-apply its nonroot user
USER 65532:65532

ENTRYPOINT [ "/usr/bin/java", "-jar" ]
