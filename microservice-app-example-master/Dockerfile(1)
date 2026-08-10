FROM node:8

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies (node-sass requires devDependencies/build tools to build)
RUN npm install

# Copy the rest of the application
COPY . .

# Default environment variables
ENV PORT=8080
ENV AUTH_API_ADDRESS=http://auth-api:8000
ENV TODOS_API_ADDRESS=http://todos-api:8082

EXPOSE 8080

CMD ["npm", "start"]
