FROM node:24
WORKDIR /app
EXPOSE 8080
COPY *.js ./
COPY package.json ./
RUN npm install
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]
