FROM paperist/texlive-ja:debian@sha256:0caa514ec1c102f22b653779cfed08c718457fef6e9ed0e855c0b6c187e762b1

ARG USERNAME=user-name-goes-here
ARG USER_UID=1000
ARG USER_GID=$USER_UID

# Create the user
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME

# Install packages
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    git \
    curl \
    wget \
    unzip \
    make \
    && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Set the user
USER $USERNAME
