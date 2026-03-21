# 🚀 Django + Vue3 + PostgreSQL + Docker + Nginx

## 👉 AI IDE 技能与规则一体化生产指南（工程实践版）

> 面向 **OpenClaw / Cursor / Trae 等 AI IDE** 的可落地方案
> 核心理念：**少技能 + 强规则 + 标准化架构**

---

# 📋 目录

* [技术栈概述](#技术栈概述)
* [AI IDE 能力设计](#ai-ide-能力设计)
* [技能体系（精简高质量）](#技能体系精简高质量)
* [规则系统（核心）](#规则系统核心)
* [快速安装脚本](#快速安装脚本)
* [项目结构模板](#项目结构模板)
* [Docker 生产配置](#docker-生产配置)
* [Nginx 配置](#nginx-配置)
* [Django 配置](#django-配置)
* [使用示例（AI 驱动开发）](#使用示例ai-驱动开发)
* [安全与最佳实践](#安全与最佳实践)

---

# 🧱 技术栈概述

```
Frontend:
Vue 3 + TypeScript + Vite + Element Plus + Pinia

Backend:
Django + Django REST Framework + ASGI + Gunicorn

Database:
PostgreSQL + Redis

Deployment:
Docker Compose + Nginx
```

---

# 🧠 AI IDE 能力设计

```text
AI 开发能力 = Skills（能力模板） + Rules（行为约束） + Context（代码）
```

| 模块                   | 作用     | 优先级   |
| -------------------- | ------ | ----- |
| Skills               | 提供能力框架 | ⭐⭐    |
| Rules (.cursorrules) | 控制输出质量 | ⭐⭐⭐⭐⭐ |
| 项目结构                 | 提供上下文  | ⭐⭐⭐⭐  |

---

# 🔧 技能体系（精简高质量）

> 推荐仅使用 **少量高质量技能 + 自定义技能**

---

## 📁 技能目录

```bash
~/.openclaw/skills/
```

---

## 1️⃣ 架构设计技能

```md
# architecture.md

You are a senior system architect.

Focus on:
- Scalability
- Maintainability
- Separation of concerns
- Microservice-ready design

Rules:
- Stateless services preferred
- Clear module boundaries
- API-first design
```

---

## 2️⃣ Django 专家技能

```md
# django-expert.md

You are a Django expert.

Stack:
- Django + DRF + PostgreSQL

Rules:
- Use ViewSets (not function views)
- Business logic in services layer
- Keep models minimal
- Use serializers strictly

Performance:
- select_related / prefetch_related
- Avoid N+1 queries

Deployment:
- ASGI + Gunicorn + UvicornWorker
```

---

## 3️⃣ Vue3 专家技能

```md
# vue3-expert.md

You are a Vue 3 + TypeScript expert.

Rules:
- Composition API only
- <script setup>
- Strict typing

State:
- Use Pinia
- Modular store design

UI:
- Element Plus
- Reusable components
```

---

## 4️⃣ Docker 专家技能

```md
# docker-expert.md

You are a Docker expert.

Rules:
- Multi-stage builds
- Non-root containers
- Healthchecks required

Production:
- Use docker-compose
- Persist data with volumes
- Avoid latest tag
```

---

# 📜 规则系统（核心）

## 推荐规则来源

* Cursor 规则体系
* GitHub 社区规则仓库

---

## 安装基础规则

```bash
git clone https://github.com/PatrickJS/awesome-cursorrules.git
```

---

## 使用方式（精选）

```bash
cp awesome-cursorrules/rules/python-django-*/.cursorrules backend/
cp awesome-cursorrules/rules/vue3-*/.cursorrules frontend/
```

---

## ⭐ 项目级规则（推荐）

---

### backend/.cursorrules

```md
# Django Backend Rules

## Architecture
- Layered: views -> services -> models
- No business logic in views

## API
- DRF ViewSets only
- RESTful design
- Versioning: /api/v1/

## Database
- PostgreSQL
- UUID primary keys
- Index all foreign keys

## Security
- Validate all inputs
- JWT authentication

## Performance
- Avoid N+1 queries
```

---

### frontend/.cursorrules

```md
# Vue 3 Rules

## Core
- Composition API
- TypeScript required

## State
- Pinia only

## API
- Centralized request layer

## UI
- Element Plus

## Performance
- Lazy loading
```

---

# ⚡ 快速安装脚本

```bash
#!/bin/bash

echo "📦 初始化 AI IDE 环境..."

# 创建技能目录
mkdir -p ~/.openclaw/skills

# 写入核心技能
cat > ~/.openclaw/skills/architecture.md << 'EOF'
You are a senior system architect.
Focus on scalability and clean architecture.
EOF

cat > ~/.openclaw/skills/django-expert.md << 'EOF'
You are a Django expert using DRF and PostgreSQL.
EOF

cat > ~/.openclaw/skills/vue3-expert.md << 'EOF'
You are a Vue 3 + TypeScript expert.
EOF

cat > ~/.openclaw/skills/docker-expert.md << 'EOF'
You are a Docker expert focusing on production deployments.
EOF

# 克隆规则库
git clone https://github.com/PatrickJS/awesome-cursorrules.git

echo "✅ 完成"
```

---

# 🗂️ 项目结构模板

```
project/
├── backend/
│   ├── config/
│   ├── apps/
│   ├── services/
│   ├── serializers/
│   ├── manage.py
│   └── .cursorrules
│
├── frontend/
│   ├── src/
│   ├── vite.config.ts
│   └── .cursorrules
│
├── nginx/
│   └── conf.d/
│
├── docker-compose.yml
└── .env
```

---

# 🐳 Docker 生产配置

## docker-compose.yml

```yaml
version: "3.9"

services:
  backend:
    build: ./backend
    volumes:
      - static:/static
      - media:/media
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7
    volumes:
      - redis_data:/data

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - static:/static
      - media:/media
      - ./nginx:/etc/nginx/conf.d
    depends_on:
      - backend

volumes:
  db_data:
  redis_data:
  static:
  media:
```

---

## Django Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y libpq5 gcc

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["gunicorn", "-k", "uvicorn.workers.UvicornWorker", "--bind", ":8000", "config.asgi:application"]
```

---

# 🌐 Nginx 配置

```nginx
upstream backend {
    server backend:8000;
}

server {
    listen 80;

    location /static/ {
        alias /static/;
    }

    location /media/ {
        alias /media/;
    }

    location /api/ {
        proxy_pass http://backend;
        proxy_set_header Host $host;
    }

    location / {
        root /usr/share/nginx/html;
        try_files $uri /index.html;
    }
}
```

---

# ⚙️ Django 配置

## 数据库

```python
import dj_database_url

DATABASES = {
    "default": dj_database_url.config()
}
```

---

## 静态文件

```python
STATIC_ROOT = "/static"
MEDIA_ROOT = "/media"
```

---

## 启动命令

```bash
python manage.py migrate
python manage.py collectstatic --noinput
```

---

# 🤖 使用示例（AI 驱动开发）

---

## 创建模块

```
Use architecture + django-expert:
Design a user system with JWT authentication and role permissions.
```

---

## API 开发

```
Follow backend/.cursorrules:
Create Product CRUD API using DRF ViewSet.
```

---

## 前端开发

```
Use vue3-expert:
Create a product table page with Element Plus and Pinia.
```

---

## 部署优化

```
Use docker-expert:
Optimize docker-compose for production with health checks.
```

---

# 🔐 安全与最佳实践

---

## 环境变量

* 使用 `.env`
* 不提交到 Git

---

## 数据安全

* PostgreSQL 定期备份
* Redis 开启持久化

---

## 容器安全

* 非 root 用户运行
* 限制资源使用

---

## API 安全

* JWT 认证
* 限流（Nginx / Django）

---

# 🎯 总结

```text
高质量 AI 开发 = 精简技能 + 强规则 + 标准架构
```

---
