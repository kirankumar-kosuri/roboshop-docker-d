FROM node:21

WORKDIR /opt/server

EXPOSE 8080

COPY *.json .

COPY *.js .

RUN npm install

ENV Mongo="true" \ 
    REDIS_URL='redis://redis:6379' \ 
    MONGO_URL="mongodb://mongodb:27017/users"

CMD [ "node","server.js" ]