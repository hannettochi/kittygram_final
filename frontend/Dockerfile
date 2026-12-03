FROM node:18
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN npm ci

COPY . .
ARG PUBLIC_URL=/kittygram
RUN npm run build

CMD ["sh", "-ec", "mkdir -p /static/frontend/kittygram && cp -r /app/build/. /static/frontend/kittygram/"]
