FROM node:24
WORKDIR /app
EXPOSE 8080
RUN npm install
COPY *.js ./
COPY package.json ./
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]
