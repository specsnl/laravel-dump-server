ARG IMAGE_REGISTRY_PHP
ARG IMAGE_TAG_PHP_VSCODE
FROM $IMAGE_REGISTRY_PHP:$IMAGE_TAG_PHP_VSCODE

# The Specsnl builder image already has this user (UID/GID 1000).
ARG USERNAME=code
ARG WORKSPACE_PATH=/workspace

RUN apt-get update \
    && apt-get install --assume-yes --no-install-recommends \
        sudo \
    && mkdir -p \
        "$WORKSPACE_PATH" \
        "/home/$USERNAME/.vscode-server/extensions" \
    && chown -R "$USERNAME": \
        "$WORKSPACE_PATH" \
        "/home/$USERNAME/.vscode-server" \
    && echo "$USERNAME" ALL=\(root\) NOPASSWD:ALL > "/etc/sudoers.d/$USERNAME" \
    && chmod 0440 "/etc/sudoers.d/$USERNAME" \
    && apt-get autoremove --assume-yes \
    && apt-get clean --assume-yes \
    && rm -rf /var/lib/apt/lists/*

WORKDIR $WORKSPACE_PATH

ENV PATH=$PATH:${WORKSPACE_PATH}/vendor/bin
