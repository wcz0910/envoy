FROM node:25.5-bullseye-slim@sha256:d8fe8639b65b0088ea094a33aa7af321bafc8734d5790cc3059f666e965f735b as node-base


FROM node-base as node-http-auth
ARG NODE_APP=.
ARG NODE_APP_NAME=http-service/server
# Add an env to save ARG
ENV NODE_APP_PATH "/app/${NODE_APP_NAME}"
COPY "$NODE_APP" /app
# Dont use exec form to interpolate correctly
CMD node $NODE_APP_PATH
