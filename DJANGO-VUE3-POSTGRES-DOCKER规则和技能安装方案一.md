# Django + Vue3 + PostgreSQL + Nginx + Docker 项目 AI IDE 技能指南

> 专为前后端分离容器化部署项目打造的 AI IDE 规则和技能安装指南

## 📋 目录

- [项目技术栈概述](#项目技术栈概述)
- [推荐仓库清单](#推荐仓库清单)
- [快速安装脚本](#快速安装脚本)
- [按组件安装详解](#按组件安装详解)
- [项目配置模板](#项目配置模板)
- [使用示例](#使用示例)

---

## 项目技术栈概述

```
┌─────────────────────────────────────────────────────────────┐
│                        前端                                  │
│   Vue 3 + Composition API + TypeScript + Element Plus + Pinia │
└─────────────────────────────────────────────────────────────┘
                              │ API
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        后端                                  │
│            Django + Django REST Framework + Gunicorn         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        数据库                                 │
│                    PostgreSQL + Redis                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        部署                                  │
│                  Docker Compose + Nginx                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 推荐仓库清单

### 1. Docker Compose 官方模板 ⭐⭐⭐⭐⭐

**仓库**: https://github.com/docker/awesome-compose

**功能**: Docker 官方维护的 Compose 模板集合

**包含相关模板**:
- `django/` - Django 开发环境
- `nginx-gunicorn/` - Nginx + Gunicorn 生产部署
- `postgres-flask/` - PostgreSQL 集成参考

**安装**:
```bash
git clone https://github.com/docker/awesome-compose.git
cd awesome-compose
```

**参考价值**:
- `django/docker-compose.yml` - Django + Docker 基础配置
- `nginx-gunicorn-flask/` - Nginx 反向代理 + Gunicorn 生产部署模式

---

### 2. vuejs-ai/skills ⭐⭐⭐⭐⭐

**仓库**: https://github.com/vuejs-ai/skills

**功能**: Vue 3 官方 AI 技能

**适用技能**:
| 技能 | 用途 |
|------|------|
| `vue-best-practices` | Vue 3 + Composition API + TypeScript 最佳实践 |
| `vue-router-best-practices` | Vue Router 4 路由管理 |
| `vue-pinia-best-practices` | Pinia 状态管理 |
| `vue-testing-best-practices` | Vitest 单元测试 |

**安装**:
```bash
npx skills add vuejs-ai/skills
```

---

### 3. antfu/skills ⭐⭐⭐⭐⭐

**仓库**: https://github.com/antfu/skills

**功能**: Vue/Vite/Nuxt 核心团队成员的专家技能

**特点**:
- Vite 构建优化
- Nuxt 3 开发指南
- TypeScript 类型安全
- 性能优化模式

**安装**:
```bash
npx skills add antfu/skills
```

---

### 4. awesome-cursorrules (Django 部分) ⭐⭐⭐⭐

**仓库**: https://github.com/PatrickJS/awesome-cursorrules

**功能**: 250+ Cursor IDE 规则文件

**适用你的规则**:
| 规则文件 | 用途 |
|----------|------|
| `python-django-best-practices-cursorrules-prompt-file/` | Django 最佳实践 |
| `python-fastapi-best-practices-cursorrules-prompt-file/` | FastAPI (可参考) |
| `vue3-composition-api-cursorrules-prompt-file/` | Vue 3 Composition API |
| `typescript-vuejs-cursorrules-prompt-file/` | TypeScript + Vue |

**安装**:
```bash
git clone https://github.com/PatrickJS/awesome-cursorrules.git
cp awesome-cursorrules/rules/python-django-*/.cursorrules ./
cp awesome-cursorrules/rules/vue3-*/.cursorrules ./
```

---

### 5. ui-ux-pro-max-skill ⭐⭐⭐⭐⭐

**仓库**: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

**功能**: 专业 UI/UX 设计系统生成

**适用场景**:
- 生成 Element Plus 配色方案
- 设计管理后台布局
- 创建组件设计规范

**安装**:
```bash
# 克隆仓库获取技能文件
git clone https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
cp -r ui-ux-pro-max-skill/.opencode/* ~/.openclaw/skills/ 2>/dev/null || \
cp -r ui-ux-pro-max-skill/* ~/.openclaw/skills/ 2>/dev/null
```

**使用示例**:
```
"Generate a design system for an admin dashboard using Element Plus"
"Create a professional color palette for a Vue3 management system"
```

---

### 6. antigravity-awesome-skills ⭐⭐⭐⭐⭐

**仓库**: https://github.com/sickn33/antigravity-awesome-skills

**功能**: 1273+ 可安装技能库

**推荐技能**:
| 技能 | 用途 |
|------|------|
| `@brainstorming` | 项目规划 |
| `@architecture` | 系统设计 |
| `@api-design-principles` | REST API 设计 |
| `@test-driven-development` | TDD 开发 |
| `@security-auditor` | 安全审查 |
| `@docker-expert` | Docker 配置 |
| `@nginx-config` | Nginx 配置 |

**安装**:
```bash
npx antigravity-awesome-skills --path ~/.openclaw/skills
```

---

### 7. obra/superpowers ⭐⭐⭐⭐⭐

**仓库**: https://github.com/obra/superpowers

**功能**: 完整 TDD 开发工作流

**特点**:
- 自动触发（无需手动调用）
- Socratic 设计讨论
- 子代理驱动开发
- Git worktree 支持

**安装**:
```bash
git clone https://github.com/obra/superpowers.git
cp -r superpowers/skills/* ~/.openclaw/skills/
```

---

### 8. supabase/supabase ⭐⭐⭐⭐

**仓库**: https://github.com/supabase/supabase

**功能**: PostgreSQL 最佳实践参考（官方维护）

**参考价值**:
- Postgres 性能优化技巧
- 索引设计模式
- 查询优化策略
- 数据库迁移最佳实践
- 生产环境配置参考

**安装**:
```bash
git clone --depth 1 https://github.com/supabase/supabase.git
# 参考其 docker-compose.yml 和数据库配置
```

---

## 快速安装脚本

### 一键安装（适用于 Trae / OpenCode）

```bash
#!/bin/bash

# 创建技能目录
mkdir -p ~/.openclaw/skills

# 1. 安装 vuejs-ai/skills (Vue 3 技能)
echo "📦 安装 Vue 3 技能..."
npx skills add vuejs-ai/skills 2>/dev/null || \
git clone https://github.com/vuejs-ai/skills.git /tmp/vuejs-ai-skills && \
cp -r /tmp/vuejs-ai-skills/skills/* ~/.openclaw/skills/

# 2. 安装 antfu/skills (Vite/Nuxt 专家)
echo "📦 安装 Antfu 技能..."
npx skills add antfu/skills 2>/dev/null || \
git clone https://github.com/antfu/skills.git /tmp/antfu-skills && \
cp -r /tmp/antfu-skills/skills/* ~/.openclaw/skills/

# 3. 安装 ui-ux-pro-max (UI/UX 设计)
echo "📦 安装 UI/UX 设计技能..."
git clone https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git /tmp/ui-ux-pro-max && \
cp -r /tmp/ui-ux-pro-max/.opencode/* ~/.openclaw/skills/ 2>/dev/null || \
cp -r /tmp/ui-ux-pro-max/* ~/.openclaw/skills/ 2>/dev/null

# 4. 安装 antigravity-awesome-skills (综合技能库)
echo "📦 安装 Antigravity 技能库..."
npx antigravity-awesome-skills --path ~/.openclaw/skills 2>/dev/null

# 5. 安装 superpowers (TDD 工作流)
echo "📦 安装 Superpowers..."
git clone https://github.com/obra/superpowers.git /tmp/superpowers 2>/dev/null
cp -r /tmp/superpowers/skills/* ~/.openclaw/skills/ 2>/dev/null

# 6. 克隆 awesome-cursorrules (规则文件)
echo "📦 克隆 Cursor 规则..."
git clone https://github.com/PatrickJS/awesome-cursorrules.git /tmp/awesome-cursorrules

# 7. 克隆 docker/awesome-compose (Docker 模板)
echo "📦 克隆 Docker Compose 模板..."
git clone https://github.com/docker/awesome-compose.git /tmp/awesome-compose

# 8. 克隆 supabase (PostgreSQL 参考)
echo "📦 克隆 Supabase PostgreSQL 参考..."
git clone --depth 1 https://github.com/supabase/supabase.git /tmp/supabase 2>/dev/null
# 参考其数据库配置和 docker-compose.yml

echo "✅ 安装完成!"
echo "📁 技能目录: ~/.openclaw/skills"
echo "📁 规则文件: /tmp/awesome-cursorrules"
echo "📁 Docker 模板: /tmp/awesome-compose"
```

---

## 按组件安装详解

### 后端：Django + PostgreSQL

#### 1. 安装 Cursor 规则 (Django)

```bash
git clone https://github.com/PatrickJS/awesome-cursorrules.git

# Django 最佳实践规则
cp awesome-cursorrules/rules/python-django-*/.cursorrules backend/

# Python 通用规则
cp awesome-cursorrules/rules/python-*/.cursorrules backend/

# 可选：FastAPI 参考规则（适合 DRF）
cp awesome-cursorrules/rules/python-fastapi-*/.cursorrules backend/
```

#### 2. Django 项目 .cursorrules 示例

```markdown
# Django 后端开发规则

## 技术栈
- Python 3.10+
- Django 4.2+
- Django REST Framework
- PostgreSQL 15+
- Gunicorn
- Docker + Docker Compose

## 代码规范
1. 使用 Django ORM，避免原始 SQL（复杂查询用 .raw()）
2. 所有模型定义 in models.py，业务逻辑 in services.py
3. API 视图用类视图 (APIView / ViewSet)
4. 序列化器分离：Serializer <-> ModelSerializer <-> HyperlinkedModelSerializer
5. 使用 django-filter 进行过滤，drf-spectacular 生成 OpenAPI

## 目录结构
```
backend/
├── config/           # Django 配置
├── apps/
│   ├── users/        # 用户模块
│   ├── orders/       # 订单模块
│   └── products/     # 产品模块
├── services/         # 业务逻辑
├── serializers/      # DRF 序列化器
├── filters/          # 过滤器
├── viewsets/        # 视图集
├── urls/            # URL 路由
└── tests/           # 测试
```

## API 设计
1. RESTful 风格，版本控制 /api/v1/
2. 错误响应：{ "error": "message", "code": "ERROR_CODE" }
3. 分页：LimitOffsetPagination，默认 20 条
4. 认证：JWT (djangorestframework-simplejwt)

## 数据库
1. 使用 PostgreSQL特有功能：UUID、JSONB、ArrayField
2. 所有表加 created_at, updated_at
3. 敏感字段加密存储
4. 索引：外键 + 频繁查询字段

## Docker 部署
1. 多阶段构建：builder -> runtime
2. 非 root 用户运行
3. 静态文件：WhiteNoise
4. 环境变量配置 secrets
```

#### 3. 参考 PostgreSQL 最佳实践

```bash
git clone --depth 1 https://github.com/supabase/supabase.git
# 参考其数据库配置、索引设计和性能优化方案
```

---

### 前端：Vue 3 + Element Plus

#### 1. 安装 Vue 技能

```bash
npx skills add vuejs-ai/skills
```

#### 2. 安装 Element Plus 相关规则

从 awesome-cursorrules 复制：

```bash
cp awesome-cursorrules/rules/vue3-*/.cursorrules frontend/
```

#### 3. Vue 项目 .cursorrules 示例

```markdown
# Vue 3 前端开发规则

## 技术栈
- Vue 3.4+ (Composition API)
- TypeScript 5.0+
- Vite 5.0+
- Element Plus
- Pinia
- Vue Router 4
- Axios / Fetch

## 代码规范
1. 组合式函数 (composables) 替代 mixins
2. 组件：<script setup lang="ts">
3. 类型定义：interface > type
4. 响应式：ref() > reactive()
5. 异步：async/await > Promise.then()
6. 样式：scoped CSS，语义化命名

## 目录结构
```
frontend/
├── src/
│   ├── api/           # API 请求
│   ├── assets/        # 静态资源
│   ├── components/     # 公共组件
│   │   ├── common/    # 通用组件
│   │   └── business/  # 业务组件
│   ├── composables/   # 组合式函数
│   ├── directives/    # 指令
│   ├── layouts/       # 布局组件
│   ├── router/        # 路由
│   ├── stores/        # Pinia 状态
│   ├── types/         # TypeScript 类型
│   ├── utils/         # 工具函数
│   ├── views/         # 页面
│   └── App.vue
├── .env.production    # 生产环境变量
├── .env.development   # 开发环境变量
└── vite.config.ts
```

## Element Plus 组件规范
1. 按需引入：import { ElButton } from 'element-plus'
2. 表单验证：async-validator
3. 表格：el-table + el-pagination
4. 弹窗：ElMessageBox 确认，ElDialog 编辑
5. 图标：@element-plus/icons-vue

## API 调用
1. 统一封装 axios 实例
2. 请求拦截：添加 JWT Token
3. 响应拦截：统一错误处理
4. 类型化响应：<T> 泛型

## 状态管理 (Pinia)
1. 按模块划分 store
2. getters 替代 computed
3. actions 处理异步
4. 持久化：pinia-plugin-persistedstate

## Docker 部署
1. 多阶段构建：builder -> nginx
2. Nginx 托管静态文件
3. API 代理到后端 /api/
```

---

### DevOps：Docker + Nginx

#### 1. Docker Compose 模板参考

```bash
git clone https://github.com/docker/awesome-compose.git
# 参考以下模板：
# awesome-compose/django/
# awesome-compose/nginx-gunicorn/
```

#### 2. 项目 docker-compose.yml 示例

```yaml
version: '3.8'

services:
  # 后端 Django
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: django_app
    restart: unless-stopped
    environment:
      - DEBUG=0
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
      - REDIS_URL=redis://cache:6379/0
      - SECRET_KEY=${SECRET_KEY}
    volumes:
      - backend_data:/app
    depends_on:
      - db
      - cache
    networks:
      - backend_network

  # 数据库 PostgreSQL
  db:
    image: postgres:15-alpine
    container_name: postgres_db
    restart: unless-stopped
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./backup:/backup
    networks:
      - backend_network

  # Redis 缓存
  cache:
    image: redis:7-alpine
    container_name: redis_cache
    restart: unless-stopped
    networks:
      - backend_network

  # Nginx 反向代理
  nginx:
    image: nginx:alpine
    container_name: nginx_proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./nginx/ssl:/etc/nginx/ssl
      - static_files:/static
      - media_files:/media
    depends_on:
      - backend
    networks:
      - backend_network

volumes:
  postgres_data:
  backend_data:
  static_files:
  media_files:

networks:
  backend_network:
    driver: bridge
```

#### 3. Nginx 配置示例

```nginx
# nginx/conf.d/backend.conf

upstream django_backend {
    server backend:8000;
}

server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;

    # 静态文件
    location /static/ {
        alias /static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # 媒体文件
    location /media/ {
        alias /media/;
        expires 7d;
    }

    # API 代理
    location /api/ {
        proxy_pass http://django_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        client_max_body_size 10M;
    }

    # WebSocket 支持
    location /ws/ {
        proxy_pass http://django_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }

    # 前端静态文件
    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
        expires 1h;
    }
}
```

#### 4. Django Dockerfile 示例

```dockerfile
# backend/Dockerfile

# ===== Builder Stage =====
FROM python:3.11-slim as builder

WORKDIR /app

# 安装构建依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# 安装 Python 依赖
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# ===== Runtime Stage =====
FROM python:3.11-slim as runtime

WORKDIR /app

# 创建非 root 用户
RUN groupadd -r appgroup && useradd -r -g appgroup appuser

# 安装运行时依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    && rm -rf /var/lib/apt/lists/*

# 复制依赖
COPY --from=builder /root/.local /home/appuser/.local
COPY --chown=appuser:appgroup . .

# 切换用户
USER appuser

# 环境变量
ENV PATH=/home/appuser/.local/bin:$PATH
ENV PYTHONUNBUFFERED=1
ENV DJANGO_SETTINGS_MODULE=config.settings.production

# 暴露端口
EXPOSE 8000

# 启动命令
CMD ["gunicorn", "--bind", ":8000", "--workers", "4", "--threads", "2", "config.asgi:application"]
```

---

## 项目配置模板

### 完整项目结构

```
my-project/
├── backend/                    # Django 后端
│   ├── config/               # Django 配置
│   ├── apps/                 # 业务应用
│   ├── services/             # 业务逻辑
│   ├── serializers/          # DRF 序列化器
│   ├── tests/                # 测试
│   ├── manage.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .cursorrules         # AI IDE 规则
│
├── frontend/                  # Vue 3 前端
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── composables/
│   │   ├── router/
│   │   ├── stores/
│   │   └── views/
│   ├── Dockerfile
│   ├── vite.config.ts
│   ├── .env
│   └── .cursorrules         # AI IDE 规则
│
├── nginx/                     # Nginx 配置
│   ├── conf.d/
│   │   └── backend.conf
│   └── ssl/
│
├── docker-compose.yml
├── docker-compose.prod.yml
└── .env.example
```

### .env.example

```bash
# Django
SECRET_KEY=your-secret-key-here
DEBUG=0
ALLOWED_HOSTS=example.com,www.example.com

# Database
DB_ENGINE=django.db.backends.postgresql
DB_NAME=mydb
DB_USER=user
DB_PASSWORD=pass
DB_HOST=db
DB_PORT=5432

# Redis
REDIS_URL=redis://cache:6379/0

# CORS
CORS_ALLOWED_ORIGINS=https://example.com

# Email
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USE_TLS=1
EMAIL_HOST_USER=noreply@example.com
EMAIL_HOST_PASSWORD=email-password
```

---

## 使用示例

### 场景 1：创建新功能模块

**提示词**：
```
Use @brainstorming to design a user authentication module for my Django + Vue3 project.
Follow Django best practices for the API and Vue best practices for the frontend.
```

### 场景 2：数据库设计

**提示词**：
```
Use @postgres skill: Design a PostgreSQL schema for an e-commerce order system.
Include tables for orders, order_items, products, and users with proper indexes.
```

### 场景 3：API 开发

**提示词**：
```
Follow the .cursorrules in backend/: Create a REST API for product CRUD operations.
Use Django REST Framework with ModelViewSet, proper serialization, and pagination.
```

### 场景 4：前端组件开发

**提示词**：
```
Use vue skill: Create a product listing page with:
- Element Plus el-table for display
- el-pagination for pagination
- el-dialog for product editing
- Pinia store for state management
```

### 场景 5：Docker 部署配置

**提示词**：
```
Use @docker-expert: Help me configure Docker Compose for production deployment.
Include health checks, resource limits, and log rotation.
```

### 场景 6：UI/UX 设计

**提示词**：
```
Use ui-ux-pro-max: Generate a design system for an admin dashboard.
Use Element Plus component library with a professional color scheme.
```

---

## 安全注意事项

1. **敏感信息**：不要将 `.env` 文件提交到 Git
2. **依赖审查**：定期运行 `pip audit` 和 `npm audit`
3. **规则来源**：仅使用官方或可信维护者的规则
4. **隔离测试**：新技能在测试环境验证后再用于生产

---

## 资源链接

- [Docker Compose 官方文档](https://docs.docker.com/compose/)
- [Django 文档](https://docs.djangoproject.com/)
- [Vue 3 文档](https://vuejs.org/)
- [PostgreSQL 文档](https://www.postgresql.org/)
- [Nginx 文档](https://nginx.org/en/docs/)

---

*最后更新: 2026-03-21*
