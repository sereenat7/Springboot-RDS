<div align="center">

# 🚀 Lab 5 — EC2 Application Connected to Amazon RDS

**Spring Boot RealWorld API · PostgreSQL · AWS EC2**

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)](https://aws.amazon.com/ec2/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)

---

👤 **Sereena Thomas** &nbsp;|&nbsp; ☁️ Cloud Computing Lab &nbsp;|&nbsp; 🔗 [http://65.2.182.149](http://65.2.182.149)

</div>

---

## 📖 Overview

This project demonstrates the deployment of a **Spring Boot RealWorld API** on an **AWS EC2 instance**, securely integrated with **Amazon RDS PostgreSQL**. The application performs full **CRUD** operations via REST APIs backed by a managed PostgreSQL database.

### Objectives

- 🚀 Deploy a Spring Boot application on EC2
- 🗄️ Configure and connect Amazon RDS PostgreSQL
- 🔁 Demonstrate full CRUD operations through REST APIs
- 🔐 Implement secure AWS networking and IAM best practices
- 🌐 Use Nginx as a production-style reverse proxy

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│           User (Browser / curl / Postman)   │
└───────────────────────┬─────────────────────┘
                        │ Internet
                        ▼
┌─────────────────────────────────────────────┐
│          EC2 Instance (Ubuntu 24.04)        │
│  ┌──────────────────────────────────────┐   │
│  │         Nginx  ← Port 80             │   │
│  └─────────────────┬────────────────────┘   │
│                    │ proxy_pass              │
│  ┌─────────────────▼────────────────────┐   │
│  │     Spring Boot App ← Port 8080      │   │
│  └─────────────────┬────────────────────┘   │
└────────────────────┼────────────────────────┘
                     │ JDBC (Port 5432)
                     ▼
┌─────────────────────────────────────────────┐
│       Amazon RDS PostgreSQL (Private)       │
└─────────────────────────────────────────────┘
```

---

## 🔐 Security Configuration

### EC2 Security Group

| Port | Protocol | Source      | Purpose               |
| ---- | -------- | ----------- | --------------------- |
| 22   | TCP/SSH  | My IP only  | Remote administration |
| 80   | TCP/HTTP | 0.0.0.0/0   | Public web access     |
| 8080 | TCP      | Not exposed | Internal app only     |

### RDS Security Group

| Port | Protocol   | Source             | Purpose              |
| ---- | ---------- | ------------------ | -------------------- |
| 5432 | PostgreSQL | EC2 Security Group | Database access only |

> 🔒 **Public access for RDS is disabled.** The database is accessible **only** from the EC2 instance via private networking.

---

## 👥 IAM Configuration

Two IAM groups were created following **least privilege access** principles:

| Group        | Permissions                       | Assigned To         |
| ------------ | --------------------------------- | ------------------- |
| `EC2-Admin`  | Manage EC2 instances              | EC2 operations user |
| `S3-Support` | Limited read/support access to S3 | S3 support user     |

This ensures **role separation** and **security compliance** across the infrastructure.

---

## ⚙️ Deployment Steps

### 1 — Launch EC2 Instance

| Setting       | Value            |
| ------------- | ---------------- |
| AMI           | Ubuntu 24.04 LTS |
| Instance Type | t3.small         |
| Region        | us-east-1        |
| Key Pair      | Created for SSH  |

---

### 2 — Install Dependencies

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk nginx git

# Verify Java installation
java -version
```

---

### 3 — Clone & Build the Application

```bash
git clone https://github.com/gothinkster/spring-boot-realworld-example-app.git
cd spring-boot-realworld-example-app
./gradlew build -x test -x spotlessCheck -x spotlessJava
```

> The build generates a runnable Spring Boot JAR in `build/libs/`.

---

## 🗄️ Amazon RDS PostgreSQL Configuration

| Setting       | Value       |
| ------------- | ----------- |
| Engine        | PostgreSQL  |
| Database Name | `lab5-db`   |
| Port          | 5432        |
| Public Access | ❌ Disabled |
| Inbound Rule  | EC2 SG only |

RDS provides automated backups, high availability, and a secure managed database service.

---

## 🔧 Application Configuration

### `application.properties`

```properties
spring.datasource.url=jdbc:postgresql://<RDS-ENDPOINT>:5432/lab5-db
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}

spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
```

Set the database password securely as an environment variable:

```bash
export DB_PASSWORD=yourpassword
```

---

## 🌐 Nginx Reverse Proxy

Nginx forwards HTTP traffic from port 80 to the Spring Boot app on port 8080:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
sudo systemctl restart nginx
```

---

## 🔄 systemd Service (Auto-start on Reboot)

```bash
sudo nano /etc/systemd/system/realworld.service
```

```ini
[Unit]
Description=Spring Boot RealWorld Application
After=network.target

[Service]
User=ubuntu
ExecStart=/usr/bin/java -jar /home/ubuntu/spring-boot-realworld-example-app/build/libs/*.jar
SuccessExitStatus=143
Restart=always
Environment=DB_PASSWORD=yourpassword

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable realworld
sudo systemctl start realworld
```

---

## 🗃️ Database Schema

### Tables

| Table          | Description                        |
| -------------- | ---------------------------------- |
| `users`        | Registered user accounts           |
| `articles`     | Blog articles by users             |
| `tags`         | Tags for article categorisation    |
| `article_tags` | Join table linking articles ↔ tags |

### Relationships

```
users.id        ←──  articles.author_id
articles.id     ←──  article_tags.article_id
tags.id         ←──  article_tags.tag_id
```

---

## 🔁 CRUD Operations

### ✅ Create

- User registration → `POST /users`
- Article creation with tags → `POST /articles`

### ✅ Read

- User authentication → `POST /users/login`
- Fetch all articles → `GET /articles`
- Verified directly in PostgreSQL:
  ```sql
  SELECT * FROM users;
  SELECT * FROM articles;
  ```

### ✅ Update

- Update user profile → `PUT /user`
- Verified updated values in RDS PostgreSQL

### ✅ Delete

- Delete article → `DELETE /articles/{slug}`
- Confirmed deletion in database

---

## 🌍 Live Application

> 🔗 **[http://65.2.182.149/articles](http://65.2.182.149/articles)**

All API endpoints are routed securely through Nginx to the Spring Boot backend.

---

## ✅ Summary

| ✅  | Achievement                                        |
| --- | -------------------------------------------------- |
| 🔁  | All CRUD operations implemented and verified       |
| 🔐  | Database access restricted via Security Groups     |
| 👥  | IAM roles follow least-privilege principles        |
| ♻️  | Auto-restart ensured using `systemd`               |
| 🌐  | Nginx configured as production-ready reverse proxy |

---

<div align="center">

Made with ☁️ on AWS &nbsp;·&nbsp; Spring Boot + PostgreSQL + EC2

</div>
