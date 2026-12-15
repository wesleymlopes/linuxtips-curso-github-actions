FROM node:20-alpine

ARG GH_PACKAGES_TOKEN
RUN if [ -n "$GH_PACKAGES_TOKEN" ]; then \
    npm config set //npm.pkg.github.com/:_authToken=$GH_PACKAGES_TOKEN && \
    npm config set @wesleymlopes:registry=https://npm.pkg.github.com ; \
  fi

WORKDIR /app
COPY src/package*.json ./
RUN  npm ci --omit=dev
COPY src/ .
EXPOSE 3000
CMD ["npm", "start"]