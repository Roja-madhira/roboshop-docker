FROM node:24
WORKDIR /app
EXPOSE 8080
RUN npm install
COPY package.json ./
COPY *.js ./
ENV REDIS_HOST=redis
ENV CATALOGUE_HOST=catalogue
ENV CATALOGUE_PORT=8080
CMD ["node", "server.js"]