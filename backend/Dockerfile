FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /backend
COPY . .
RUN npm ci --omit=dev
RUN addgroup --system nodejs \
  && adduser --system nodejs
RUN chown -R nodejs:nodejs /backend
USER nodejs
CMD ["node", "index.js"]