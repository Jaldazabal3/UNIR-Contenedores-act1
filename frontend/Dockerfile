FROM node:22-alpine
WORKDIR /frontend
COPY . .
RUN npm ci
CMD [ "npm","run","dev","--","--host", "0.0.0.0" ]