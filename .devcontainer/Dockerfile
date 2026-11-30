ARG NODE_VARIANT=26@sha256:294bebcbbc229249a8eb0867cf305e82aee9c307e95d46b02518c3335a663b51
FROM mcr.microsoft.com/devcontainers/javascript-node:${NODE_VARIANT}

# Install Bun globally (accessible to all users)
RUN curl -fsSL https://bun.sh/install | BUN_INSTALL=/usr/local bash

# Install Playwright browser system dependencies
RUN npx -y playwright install-deps chromium webkit

EXPOSE 4321
