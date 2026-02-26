FROM mcr.microsoft.com/devcontainers/java:1-21-bookworm

# Temporarily disable Yarn repo to avoid GPG error during apt-get update
RUN if [ -f /etc/apt/sources.list.d/yarn.list ]; then \
  mv /etc/apt/sources.list.d/yarn.list /etc/apt/sources.list.d/yarn.list.disabled ; \
  fi \
  && apt-get update \
  && apt-get install -y maven curl tar gzip httpie \
  && rm -rf /var/lib/apt/lists/*

# Install GraalVM CE 21
RUN curl -L -o /tmp/graalvm.tar.gz \
  https://download.oracle.com/graalvm/21/latest/graalvm-jdk-21_linux-x64_bin.tar.gz \
  && mkdir -p /opt/graalvm \
  && tar -xzf /tmp/graalvm.tar.gz -C /opt/graalvm --strip-components=1 \
  && rm /tmp/graalvm.tar.gz

ENV GRAALVM_HOME=/opt/graalvm
ENV JAVA_HOME=/opt/graalvm
ENV PATH=/opt/graalvm/bin:$PATH

USER vscode

# Install JBang (required for Quarkus CLI)
RUN curl -Ls https://sh.jbang.dev | bash -s - app setup

# Install Quarkus CLI via JBang
ENV PATH=/home/vscode/.jbang/bin:$PATH
RUN jbang trust add https://repo1.maven.org/maven2/io/quarkus/quarkus-cli/ \
  && jbang app install --fresh --force quarkus@quarkusio