FROM node
WORKDIR /app
COPY  package.json .
RUN npm install
COPY . .
ENV MONGODB_USER=uday
ENV MONGODB_PASSWORD=secret
EXPOSE 80
CMD [ "npm", "start" ]
