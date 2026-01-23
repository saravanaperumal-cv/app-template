FROM 857545368513.dkr.ecr.ap-south-1.amazonaws.com/dawn:4.1.0

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

ARG BUF_VERSION=1.64.0
RUN curl -sSL \
  "https://github.com/bufbuild/buf/releases/download/v${BUF_VERSION}/buf-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/buf \
  && chmod +x /usr/local/bin/buf

