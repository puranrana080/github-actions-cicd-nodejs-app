# 🚀 Node.js + Docker + Docker Compose Setup

This project demonstrates how to build and run a simple Node.js application using Docker and Docker Compose.

---

## 📦 **1. Project Setup**

Initialize a Node.js project:

```bash
npm init
```

Install dependencies:

```bash
npm install express
npm install @types/express --save-dev
```

---

## ⚙️ **2. Configure `package.json`**

Add the start script:

```json
"scripts": {
  "start": "node index.js"
}
```

Enable ES modules:

```json
"type": "module"
```

---

## 📝 **3. Create Entry File**

Create a file named:

```
index.js
```

---

## 🐳 **4. Docker Setup**

### 📄 Create `Dockerfile`

```Dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json ./

RUN npm install

COPY . .

EXPOSE 8080

CMD ["node", "index.js"]
```

---

## 🔨 **5. Build Docker Image**

```bash
docker build -t api .
```

---

## ▶️ **6. Run Docker Container**

```bash
docker run -it --rm -p 8080:8080 api
```

---

## ⚙️ **7. Docker Compose Setup**

### 📄 Create `docker-compose.yml`

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "8080:8080"
```

---

## 🚀 **8. Run with Docker Compose**

Start services:

```bash
docker compose up -d
```

Stop services:

```bash
docker compose down
```

---

## 🔍 **9. Useful Commands**

Check running containers:

```bash
docker ps
```

Check if port 8080 is in use (Windows):

```bash
netstat -ano | findstr :8080
```

Validate Docker Compose file:

```bash
docker compose config
```

---

## 📁 **10. Project Structure**

```
.
├── Dockerfile
├── docker-compose.yml
├── package.json
├── index.js
```







