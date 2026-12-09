FROM node:24
WORKDIR /app
EXPOSE 8080
RUN npm install
COPY package.json ./
COPY *.js ./
ENV REDIS_URL="redis://redis:6379" 
ENV MONGO_URL="mongodb://mongodb:27017/users"
CMD ["node", "server.js"]