FROM node:24-bookworm

WORKDIR /workspace

COPY package.json package-lock.json ./

RUN npm ci

COPY services ./services
COPY tsconfig.json ./tsconfig.json

RUN cd services/books-api && npx tsoa routes && npx tsoa spec
RUN cd services/warehouse-api && npx tsoa routes && npx tsoa spec
RUN cd services/orders-api && npx tsoa routes && npx tsoa spec

RUN node services/swagger-api/src/combine-swagger.cjs

WORKDIR /workspace/services/swagger-api

EXPOSE 3000

CMD ["npm", "run", "start"]
