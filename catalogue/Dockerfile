FROM node:20.19.5-alpine3.22 AS builder
WORKDIR /opt/server
EXPOSE 8080
COPY package.json .
COPY server.js .
RUN npm install



FROM node:20.19.5-alpine3.22
# Create a group and user
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
WORKDIR /opt/server
COPY --from=builder /opt/server /opt/server/
EXPOSE 8080
LABEL com.project="roboshop"\
      component="catalogue" \
      created_by="docker-compose"
ENV Mongo="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"
RUN chown -R roboshop:roboshop /opt/server
USER roboshop
CMD [ "server.js" ]
ENTRYPOINT [ "node" ]




# FROM node:20
# WORKDIR /opt/server
# EXPOSE 8080
# COPY package.json .
# COPY server.js .
# RUN npm install
# ENV Mongo="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD [ "node","server.js" ]

