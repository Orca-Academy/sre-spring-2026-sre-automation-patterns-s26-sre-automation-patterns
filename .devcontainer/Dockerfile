# Use the of/devcontainer-base image
FROM mcr.microsoft.com/devcontainers/base:bookworm

ARG USERNAME=vscode


# Used to persist bash history as per https://code.visualstudio.com/remote/advancedcontainers/persist-bash-history
RUN SNIPPET="export PROMPT_COMMAND='history -a' && export HISTFILE=/commandhistory/.bash_history" \
    && mkdir /commandhistory \
    && touch /commandhistory/.bash_history \
    && chown -R $USERNAME /commandhistory \
    && echo "$SNIPPET" >> "/home/$USERNAME/.bashrc"



RUN curl -sL https://hey-release.s3.us-east-2.amazonaws.com/hey_linux_amd64 -o /usr/local/bin/hey && \
    chmod +x /usr/local/bin/hey

# Install the OpenShift CLI
RUN curl -s https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.18.16/openshift-client-linux.tar.gz | \
    tar xz -C /usr/local/bin oc kubectl && \
    oc version
