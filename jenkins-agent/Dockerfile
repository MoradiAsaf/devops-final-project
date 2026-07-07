# Jenkins inbound agent with Terraform + Ansible
# Build:  docker build -t jenkins-agent-tools .
FROM jenkins/inbound-agent:latest-jdk17

USER root

ARG TF_VERSION=1.9.8

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl unzip git python3 python3-pip openssh-client sshpass ca-certificates && \
    pip3 install --no-cache-dir --break-system-packages ansible && \
    curl -fsSL https://releases.hashicorp.com/terraform/${TF_VERSION}/terraform_${TF_VERSION}_linux_amd64.zip -o /tmp/tf.zip && \
    unzip /tmp/tf.zip -d /usr/local/bin && rm /tmp/tf.zip && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

USER jenkins

RUN terraform -version && ansible --version
