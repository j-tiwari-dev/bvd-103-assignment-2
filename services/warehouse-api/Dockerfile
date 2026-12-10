FROM node:24-bookworm

WORKDIR /workspace

COPY package.json package-lock.json ./

RUN npm ci

COPY services ./services
COPY tsconfig.json ./tsconfig.json

WORKDIR /workspace/services/warehouse-api

RUN npx tsoa routes && npx tsoa spec

EXPOSE 3000

CMD ["npm", "run", "start"]
