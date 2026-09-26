FROM node:22-alpine
WORKDIR /frontend
COPY . .
RUN npm ci
CMD [ "npm","run","dev" ]