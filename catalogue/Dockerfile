FROM nodejs:24.23.0
# WORKDIR create /app and move the inside the /app
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY server.js ./
RUN npm install 
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]
