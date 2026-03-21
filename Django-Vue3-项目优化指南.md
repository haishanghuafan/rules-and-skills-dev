# Django + Vue3 + PostgreSQL + Nginx + Docker 项目优化指南

> 专为**已有项目**的修正和优化而设计
> 整合精简理念与生产实践，提供可落地的优化方案

---

## 📋 目录

- [优化理念](#优化理念)
- [快速诊断清单](#快速诊断清单)
- [后端优化（Django）](#后端优化django)
- [前端优化（Vue3）](#前端优化vue3)
- [数据库优化（PostgreSQL）](#数据库优化postgresql)
- [部署优化（Docker + Nginx）](#部署优化docker--nginx)
- [AI IDE 配置优化](#ai-ide-配置优化)
  - [快速安装脚本](#1-快速安装脚本)
  - [项目规则安装脚本](#2-项目规则安装脚本)
  - [手动安装步骤](#3-手动安装步骤)
  - [精简技能配置](#4-精简技能配置)
  - [项目级规则文件](#5-项目级规则文件)
- [优化检查清单](#优化检查清单)

---

## 优化理念

```text
项目优化 = 诊断问题 + 渐进改进 + 验证效果
```

### 核心原则

1. **不推倒重来** - 在现有基础上改进
2. **渐进式优化** - 分阶段实施，降低风险
3. **可验证改进** - 每个优化点都有明确的验证方式
4. **保持简洁** - 避免过度工程化

---

## 快速诊断清单

### 1. 项目健康度检查

运行以下命令检查项目状态：

```bash
# 后端检查
cd backend
python manage.py check              # Django 系统检查
python manage.py showmigrations     # 查看迁移状态
pip list --outdated                 # 检查过期依赖

# 前端检查
cd frontend
npm outdated                        # 检查过期包
npm audit                           # 安全检查

# Docker 检查
docker-compose ps                   # 查看容器状态
docker-compose logs --tail=100      # 查看日志
docker system df                    # 检查磁盘使用
```

### 2. 常见问题诊断

| 症状 | 可能原因 | 检查位置 |
|------|---------|---------|
| 页面加载慢 | 静态文件未压缩/Nginx配置不当 | nginx.conf, 前端构建配置 |
| API 响应慢 | N+1查询/缺少索引 | Django views, PostgreSQL |
| 内存占用高 | 未使用连接池/缓存不当 | Django settings, Redis |
| 构建时间长 | Dockerfile未优化 | Dockerfile, .dockerignore |
| 类型错误 | TypeScript配置不当 | tsconfig.json, 组件类型 |

---

## 后端优化（Django）

### 1. 代码结构优化

#### 当前问题检查

```bash
# 检查是否有业务逻辑混在 views 中
grep -r "def get.*request" backend/apps/ --include="*.py" | wc -l

# 检查模型文件大小（过大需要拆分）
find backend -name "models.py" -exec wc -l {} \;

# 检查是否有原始 SQL
grep -r "raw\|execute" backend/apps/ --include="*.py"
```

#### 推荐目录结构

```
backend/
├── config/                    # 配置目录
│   ├── settings/
│   │   ├── base.py           # 基础配置
│   │   ├── development.py    # 开发配置
│   │   └── production.py     # 生产配置
│   ├── urls.py               # 根路由
│   └── wsgi.py/asgi.py       # 入口文件
│
├── apps/                      # 业务应用
│   ├── users/
│   │   ├── models/           # 模型拆分
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   └── profile.py
│   │   ├── services/         # 业务逻辑层
│   │   │   ├── __init__.py
│   │   │   └── user_service.py
│   │   ├── serializers/      # 序列化器
│   │   ├── views/            # 视图
│   │   └── urls.py
│   └── ...
│
├── services/                  # 跨应用服务
├── utils/                     # 工具函数
├── tests/                     # 测试目录
└── requirements/
    ├── base.txt
    ├── development.txt
    └── production.txt
```

#### 优化步骤

**步骤1：分离业务逻辑**

```python
# ❌ 优化前：业务逻辑在 View 中
class OrderViewSet(viewsets.ModelViewSet):
    def create(self, request):
        # 复杂的业务逻辑...
        if user.balance < amount:
            return Response({'error': '余额不足'})
        # 更多业务逻辑...

# ✅ 优化后：业务逻辑在 Service 层
class OrderService:
    @staticmethod
    def create_order(user, amount, items):
        if user.balance < amount:
            raise InsufficientBalance()
        # 业务逻辑...
        return order

class OrderViewSet(viewsets.ModelViewSet):
    def create(self, request):
        try:
            order = OrderService.create_order(
                user=request.user,
                amount=request.data['amount'],
                items=request.data['items']
            )
            return Response(OrderSerializer(order).data)
        except InsufficientBalance as e:
            return Response({'error': str(e)}, status=400)
```

**步骤2：优化模型设计**

```python
# ❌ 优化前：大模型
class User(AbstractUser):
    # 50+ 个字段...

# ✅ 优化后：模型拆分
class User(AbstractUser):
    """核心用户模型 - 只保留认证相关字段"""
    email = models.EmailField(unique=True)
    is_active = models.BooleanField(default=True)

class UserProfile(models.Model):
    """用户资料 - 扩展信息"""
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    avatar = models.ImageField(upload_to='avatars/')
    bio = models.TextField(blank=True)
    # 其他非核心字段...

class UserSettings(models.Model):
    """用户设置 - 偏好配置"""
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    theme = models.CharField(max_length=20, default='light')
    notifications_enabled = models.BooleanField(default=True)
```

### 2. API 性能优化

#### N+1 查询检测与修复

```python
# ❌ 优化前：N+1 查询
class OrderViewSet(viewsets.ModelViewSet):
    def list(self, request):
        orders = Order.objects.all()  # 1次查询
        data = []
        for order in orders:
            data.append({
                'id': order.id,
                'user_name': order.user.name,  # N次查询
                'product_name': order.product.name,  # N次查询
            })

# ✅ 优化后：使用 select_related + prefetch_related
class OrderViewSet(viewsets.ModelViewSet):
    queryset = Order.objects.select_related(
        'user', 'product'
    ).prefetch_related(
        'items', 'logs'
    )

# ✅ 或使用 Serializer 优化
class OrderSerializer(serializers.ModelSerializer):
    user_name = serializers.CharField(source='user.name', read_only=True)
    product_name = serializers.CharField(source='product.name', read_only=True)
    
    class Meta:
        model = Order
        fields = ['id', 'user_name', 'product_name', 'items']
```

#### 添加数据库索引

```python
class Order(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE, db_index=True)
    status = models.CharField(max_length=20, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['user', 'status']),
            models.Index(fields=['created_at', 'status']),
        ]
```

#### 实现 API 缓存

```python
# settings.py
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': os.getenv('REDIS_URL', 'redis://localhost:6379/1'),
    }
}

# views.py
from django.core.cache import cache
from django.views.decorators.cache import cache_page

class ProductViewSet(viewsets.ModelViewSet):
    @cache_page(60 * 15)  # 缓存15分钟
    def list(self, request):
        return super().list(request)
    
    def retrieve(self, request, pk=None):
        cache_key = f'product:{pk}'
        product = cache.get(cache_key)
        
        if not product:
            product = self.get_object()
            cache.set(cache_key, product, 60 * 60)  # 缓存1小时
        
        serializer = self.get_serializer(product)
        return Response(serializer.data)
```

### 3. Django 配置优化

#### 生产环境配置检查清单

```python
# config/settings/production.py

# 安全设置
DEBUG = False
ALLOWED_HOSTS = os.getenv('ALLOWED_HOSTS', '').split(',')
SECRET_KEY = os.getenv('SECRET_KEY')

# 数据库连接池
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('DB_NAME'),
        'USER': os.getenv('DB_USER'),
        'PASSWORD': os.getenv('DB_PASSWORD'),
        'HOST': os.getenv('DB_HOST'),
        'PORT': os.getenv('DB_PORT'),
        'CONN_MAX_AGE': 600,  # 连接池保持10分钟
        'OPTIONS': {
            'connect_timeout': 10,
        }
    }
}

# 静态文件
STATIC_ROOT = '/static'
STATIC_URL = '/static/'
MEDIA_ROOT = '/media'
MEDIA_URL = '/media/'

# 使用 WhiteNoise 处理静态文件
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',  # 添加
    # ...
]

WHITENOISE_STATIC_PREFIX = '/static/'

# REST Framework 优化
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.LimitOffsetPagination',
    'PAGE_SIZE': 20,
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ],
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle'
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/hour',
        'user': '1000/hour'
    }
}

# 日志配置
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'level': 'INFO',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': '/var/log/django/app.log',
            'maxBytes': 1024 * 1024 * 10,  # 10MB
            'backupCount': 5,
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': 'INFO',
            'propagate': True,
        },
    },
}
```

---

## 前端优化（Vue3）

### 1. 代码结构优化

#### 当前问题检查

```bash
# 检查组件大小
cd frontend/src
find . -name "*.vue" -exec wc -l {} \; | sort -n | tail -20

# 检查重复代码
grep -r "import { ref" components/ --include="*.vue" | wc -l

# 检查 Options API 使用
grep -r "data()" components/ --include="*.vue"
grep -r "computed:" components/ --include="*.vue"
```

#### 推荐目录结构

```
frontend/src/
├── api/                       # API 请求层
│   ├── client.ts             # axios 实例
│   ├── interceptors.ts       # 拦截器
│   ├── user.ts               # 用户相关 API
│   └── product.ts            # 产品相关 API
│
├── components/                # 组件
│   ├── common/               # 通用组件
│   │   ├── AppButton.vue
│   │   ├── AppTable.vue
│   │   └── AppForm.vue
│   └── business/             # 业务组件
│       ├── UserCard.vue
│       └── ProductList.vue
│
├── composables/               # 组合式函数
│   ├── useAuth.ts            # 认证逻辑
│   ├── useTable.ts           # 表格逻辑
│   └── useForm.ts            # 表单逻辑
│
├── layouts/                   # 布局组件
│   ├── DefaultLayout.vue
│   └── AuthLayout.vue
│
├── router/                    # 路由
│   ├── index.ts
│   └── guards.ts             # 路由守卫
│
├── stores/                    # Pinia 状态管理
│   ├── user.ts
│   ├── product.ts
│   └── index.ts
│
├── types/                     # TypeScript 类型
│   ├── user.ts
│   ├── product.ts
│   └── index.ts
│
├── utils/                     # 工具函数
│   ├── format.ts             # 格式化
│   ├── validate.ts           # 验证
│   └── storage.ts            # 本地存储
│
└── views/                     # 页面
    ├── Home.vue
    ├── User/
    │   ├── List.vue
    │   └── Detail.vue
    └── Product/
        ├── List.vue
        └── Detail.vue
```

#### 优化步骤

**步骤1：统一 API 层**

```typescript
// api/client.ts
import axios from 'axios'

const client = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000,
})

// 请求拦截器
client.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token')
    if (token) {
      config.headers.Authorization = `Bearer ${token}`
    }
    return config
  },
  (error) => Promise.reject(error)
)

// 响应拦截器
client.interceptors.response.use(
  (response) => response.data,
  (error) => {
    if (error.response?.status === 401) {
      // 处理未授权
      window.location.href = '/login'
    }
    return Promise.reject(error)
  }
)

export default client

// api/user.ts
import client from './client'
import type { User, UserListParams } from '@/types/user'

export const userApi = {
  getList: (params: UserListParams) => 
    client.get<User[]>('/users/', { params }),
  
  getById: (id: number) => 
    client.get<User>(`/users/${id}/`),
  
  create: (data: Partial<User>) => 
    client.post<User>('/users/', data),
  
  update: (id: number, data: Partial<User>) => 
    client.put<User>(`/users/${id}/`, data),
  
  delete: (id: number) => 
    client.delete(`/users/${id}/`),
}
```

**步骤2：提取可复用逻辑到 Composables**

```typescript
// composables/useTable.ts
import { ref, computed } from 'vue'
import type { Ref } from 'vue'

interface UseTableOptions<T, P> {
  fetchFn: (params: P) => Promise<{ results: T[]; count: number }>
  defaultParams?: P
  pageSize?: number
}

export function useTable<T, P extends Record<string, any>>(
  options: UseTableOptions<T, P>
) {
  const { fetchFn, defaultParams = {} as P, pageSize = 20 } = options
  
  const loading = ref(false)
  const data: Ref<T[]> = ref([])
  const total = ref(0)
  const currentPage = ref(1)
  const params = ref<P>(defaultParams)
  
  const fetchData = async () => {
    loading.value = true
    try {
      const response = await fetchFn({
        ...params.value,
        offset: (currentPage.value - 1) * pageSize,
        limit: pageSize,
      })
      data.value = response.results
      total.value = response.count
    } finally {
      loading.value = false
    }
  }
  
  const handlePageChange = (page: number) => {
    currentPage.value = page
    fetchData()
  }
  
  const handleSearch = (newParams: Partial<P>) => {
    params.value = { ...params.value, ...newParams }
    currentPage.value = 1
    fetchData()
  }
  
  // 初始加载
  fetchData()
  
  return {
    loading,
    data,
    total,
    currentPage,
    pageSize,
    fetchData,
    handlePageChange,
    handleSearch,
  }
}

// 使用示例
// views/User/List.vue
<script setup lang="ts">
import { useTable } from '@/composables/useTable'
import { userApi } from '@/api/user'
import type { User, UserListParams } from '@/types/user'

const { loading, data, total, currentPage, handlePageChange, handleSearch } = useTable<User, UserListParams>({
  fetchFn: userApi.getList,
  defaultParams: { status: 'active' },
})
</script>
```

**步骤3：Pinia Store 模块化**

```typescript
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { userApi } from '@/api/user'
import type { User } from '@/types/user'

export const useUserStore = defineStore('user', () => {
  // State
  const user = ref<User | null>(null)
  const token = ref<string>(localStorage.getItem('token') || '')
  const loading = ref(false)
  
  // Getters
  const isLoggedIn = computed(() => !!token.value)
  const userName = computed(() => user.value?.name || '')
  
  // Actions
  const login = async (credentials: { email: string; password: string }) => {
    loading.value = true
    try {
      const response = await userApi.login(credentials)
      token.value = response.token
      user.value = response.user
      localStorage.setItem('token', response.token)
      return true
    } finally {
      loading.value = false
    }
  }
  
  const logout = () => {
    token.value = ''
    user.value = null
    localStorage.removeItem('token')
  }
  
  const fetchProfile = async () => {
    if (!token.value) return
    try {
      user.value = await userApi.getProfile()
    } catch {
      logout()
    }
  }
  
  return {
    user,
    token,
    loading,
    isLoggedIn,
    userName,
    login,
    logout,
    fetchProfile,
  }
})
```

### 2. 性能优化

#### 组件懒加载

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  {
    path: '/',
    component: () => import('@/layouts/DefaultLayout.vue'),
    children: [
      {
        path: '',
        component: () => import('@/views/Home.vue'),
      },
      {
        path: '/users',
        component: () => import('@/views/User/List.vue'),
      },
      {
        path: '/products',
        component: () => import('@/views/Product/List.vue'),
        // 预加载
        meta: { preload: true },
      },
    ],
  },
]

const router = createRouter({
  history: createWebHistory(),
  routes,
})

export default router
```

#### 虚拟列表（大数据量）

```vue
<!-- components/common/VirtualList.vue -->
<template>
  <div ref="container" class="virtual-list" @scroll="handleScroll">
    <div :style="{ height: `${totalHeight}px` }" class="virtual-list-phantom">
      <div
        v-for="item in visibleItems"
        :key="item.id"
        :style="{ transform: `translateY(${item.offset}px)` }"
        class="virtual-list-item"
      >
        <slot :item="item.data" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts" generic="T">
import { ref, computed, onMounted } from 'vue'

interface Props {
  items: T[]
  itemHeight: number
  buffer?: number
}

const props = withDefaults(defineProps<Props>(), {
  buffer: 5,
})

const container = ref<HTMLElement>()
const scrollTop = ref(0)
const containerHeight = ref(0)

const totalHeight = computed(() => props.items.length * props.itemHeight)

const visibleRange = computed(() => {
  const start = Math.floor(scrollTop.value / props.itemHeight)
  const visibleCount = Math.ceil(containerHeight.value / props.itemHeight)
  
  return {
    start: Math.max(0, start - props.buffer),
    end: Math.min(props.items.length, start + visibleCount + props.buffer),
  }
})

const visibleItems = computed(() => {
  const { start, end } = visibleRange.value
  return props.items.slice(start, end).map((data, index) => ({
    id: start + index,
    data,
    offset: (start + index) * props.itemHeight,
  }))
})

const handleScroll = () => {
  scrollTop.value = container.value?.scrollTop || 0
}

onMounted(() => {
  containerHeight.value = container.value?.clientHeight || 0
})
</script>
```

### 3. 构建优化

#### Vite 配置优化

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { resolve } from 'path'

export default defineConfig({
  plugins: [vue()],
  
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
    },
  },
  
  build: {
    target: 'esnext',
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
        drop_debugger: true,
      },
    },
    rollupOptions: {
      output: {
        manualChunks: {
          // 第三方库分包
          'element-plus': ['element-plus'],
          'vue-vendor': ['vue', 'vue-router', 'pinia'],
        },
      },
    },
    // 资源内联阈值
    assetsInlineLimit: 4096,
  },
  
  optimizeDeps: {
    include: ['vue', 'vue-router', 'pinia', 'element-plus'],
  },
})
```

---

## 数据库优化（PostgreSQL）

### 1. 索引优化

#### 检查现有索引

```sql
-- 查看表索引
SELECT 
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename, indexname;

-- 查看索引使用情况
SELECT 
    schemaname,
    tablename,
    attname AS column_name,
    n_tup_read,
    n_tup_fetch
FROM pg_stats
WHERE schemaname = 'public'
ORDER BY n_tup_read DESC;

-- 查看慢查询
SELECT 
    query,
    calls,
    total_time,
    mean_time,
    rows
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 20;
```

#### 添加必要索引

```python
# models.py 中的索引优化

class Order(models.Model):
    # 单列索引
    user = models.ForeignKey(User, on_delete=models.CASCADE, db_index=True)
    status = models.CharField(max_length=20, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    
    # 复合索引
    class Meta:
        indexes = [
            # 常用查询组合
            models.Index(fields=['user', 'status']),
            models.Index(fields=['status', 'created_at']),
            
            # 部分索引（只索引特定状态）
            models.Index(
                fields=['created_at'],
                name='pending_orders_idx',
                condition=models.Q(status='pending')
            ),
        ]
```

### 2. 查询优化

#### 使用 Django Debug Toolbar 分析

```python
# settings.py (development)
INSTALLED_APPS += ['debug_toolbar']

MIDDLEWARE = ['debug_toolbar.middleware.DebugToolbarMiddleware'] + MIDDLEWARE

# urls.py
from django.conf import settings
from django.urls import path, include

if settings.DEBUG:
    urlpatterns = [
        path('__debug__/', include('debug_toolbar.urls')),
    ] + urlpatterns
```

#### 优化查询示例

```python
# ❌ 优化前
orders = Order.objects.all()
for order in orders:
    print(order.user.name)  # N+1

# ✅ 优化后：select_related
orders = Order.objects.select_related('user')

# ❌ 优化前
orders = Order.objects.all()
for order in orders:
    for item in order.items.all():  # N+1
        print(item.name)

# ✅ 优化后：prefetch_related
orders = Order.objects.prefetch_related('items')

# ✅ 优化后：Prefetch 对象控制
from django.db.models import Prefetch

orders = Order.objects.prefetch_related(
    Prefetch('items', queryset=OrderItem.objects.select_related('product'))
)
```

### 3. 连接池配置

```python
# settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        # ... 其他配置
        'CONN_MAX_AGE': 600,  # 连接保持10分钟
        'OPTIONS': {
            'connect_timeout': 10,
            'options': '-c statement_timeout=30000',  # 30秒超时
        }
    }
}
```

---

## 部署优化（Docker + Nginx）

### 1. Dockerfile 优化

#### 后端 Dockerfile（多阶段构建）

```dockerfile
# backend/Dockerfile

# ===== 构建阶段 =====
FROM python:3.11-slim as builder

WORKDIR /app

# 安装构建依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# 安装依赖
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# ===== 运行阶段 =====
FROM python:3.11-slim as runtime

WORKDIR /app

# 创建非 root 用户
RUN groupadd -r appgroup && useradd -r -g appgroup appuser

# 安装运行时依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 复制依赖
COPY --from=builder /root/.local /home/appuser/.local
COPY --chown=appuser:appgroup . .

# 创建静态文件目录
RUN mkdir -p /static /media && chown -R appuser:appgroup /static /media

# 切换用户
USER appuser

# 环境变量
ENV PATH=/home/appuser/.local/bin:$PATH
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health/ || exit 1

EXPOSE 8000

CMD ["gunicorn", "-k", "uvicorn.workers.UvicornWorker", "--bind", ":8000", "--workers", "4", "--threads", "2", "config.asgi:application"]
```

#### 前端 Dockerfile

```dockerfile
# frontend/Dockerfile

# ===== 构建阶段 =====
FROM node:20-alpine as builder

WORKDIR /app

# 先复制依赖文件（利用缓存层）
COPY package*.json ./
RUN npm ci

# 复制源码并构建
COPY . .
RUN npm run build

# ===== 运行阶段 =====
FROM nginx:alpine

# 复制构建产物
COPY --from=builder /app/dist /usr/share/nginx/html

# 复制 Nginx 配置
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 2. Docker Compose 优化

```yaml
# docker-compose.yml
version: '3.9'

services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: django_app
    restart: unless-stopped
    environment:
      - DEBUG=0
      - DATABASE_URL=postgres://${DB_USER}:${DB_PASSWORD}@db:5432/${DB_NAME}
      - REDIS_URL=redis://redis:6379/0
      - SECRET_KEY=${SECRET_KEY}
      - ALLOWED_HOSTS=${ALLOWED_HOSTS}
    volumes:
      - static_volume:/static
      - media_volume:/media
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    networks:
      - backend_network
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M

  db:
    image: postgres:15-alpine
    container_name: postgres_db
    restart: unless-stopped
    environment:
      - POSTGRES_DB=${DB_NAME}
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./backup:/backup
    networks:
      - backend_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 1G

  redis:
    image: redis:7-alpine
    container_name: redis_cache
    restart: unless-stopped
    volumes:
      - redis_data:/data
    networks:
      - backend_network
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru

  nginx:
    image: nginx:alpine
    container_name: nginx_proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
      - static_volume:/static
      - media_volume:/media
    depends_on:
      - backend
      - frontend
    networks:
      - backend_network

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: vue_frontend
    restart: unless-stopped
    networks:
      - backend_network

volumes:
  postgres_data:
  redis_data:
  static_volume:
  media_volume:

networks:
  backend_network:
    driver: bridge
```

### 3. Nginx 配置优化

```nginx
# nginx/nginx.conf

upstream django_backend {
    server backend:8000;
    keepalive 32;
}

upstream vue_frontend {
    server frontend:80;
}

# 限流配置
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=login_limit:10m rate=1r/s;

server {
    listen 80;
    server_name _;
    
    # 重定向到 HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;

    # SSL 配置
    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # 日志
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    # Gzip 压缩
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # 静态文件（Django）
    location /static/ {
        alias /static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # 媒体文件
    location /media/ {
        alias /media/;
        expires 7d;
        add_header Cache-Control "public";
    }

    # API 代理（限流）
    location /api/ {
        limit_req zone=api_limit burst=20 nodelay;
        
        proxy_pass http://django_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_connect_timeout 30s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;
        
        client_max_body_size 10M;
    }

    # 登录接口（严格限流）
    location /api/auth/login/ {
        limit_req zone=login_limit burst=5 nodelay;
        
        proxy_pass http://django_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # WebSocket 支持
    location /ws/ {
        proxy_pass http://django_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # 前端应用
    location / {
        proxy_pass http://vue_frontend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # 前端路由支持
        try_files $uri $uri/ /index.html;
    }
}
```

---

## AI IDE 配置优化

### 1. 快速安装脚本

一键安装所有必要的技能和规则：

```bash
#!/bin/bash

echo "🚀 安装 Django + Vue3 项目优化所需技能和规则..."

# 创建技能目录
mkdir -p ~/.openclaw/skills

# ============================================
# 1. 安装核心自定义技能
# ============================================
echo "📦 创建核心优化技能..."

cat > ~/.openclaw/skills/django-optimizer.md << 'EOF'
You are a Django optimization expert.

Focus on:
- Code structure improvements
- Query optimization (N+1 detection)
- Performance tuning
- Security hardening

When optimizing:
1. Analyze existing code first
2. Identify bottlenecks
3. Propose incremental changes
4. Provide before/after comparisons
EOF

cat > ~/.openclaw/skills/vue-optimizer.md << 'EOF'
You are a Vue 3 optimization expert.

Focus on:
- Component refactoring
- Performance optimization
- Type safety improvements
- Code organization

When optimizing:
1. Check current component structure
2. Identify reusable logic
3. Extract composables
4. Improve type definitions
EOF

cat > ~/.openclaw/skills/docker-optimizer.md << 'EOF'
You are a Docker deployment optimization expert.

Focus on:
- Multi-stage builds
- Security hardening
- Performance tuning
- Production best practices

When optimizing:
1. Analyze current Dockerfile
2. Identify security issues
3. Optimize build layers
4. Add health checks and monitoring
EOF

cat > ~/.openclaw/skills/postgres-optimizer.md << 'EOF'
You are a PostgreSQL optimization expert.

Focus on:
- Index optimization
- Query performance
- Connection pooling
- Database design

When optimizing:
1. Analyze slow queries
2. Identify missing indexes
3. Optimize schema design
4. Configure connection pooling
EOF

# ============================================
# 2. 克隆 awesome-cursorrules（规则库）
# ============================================
echo "📦 克隆 Cursor 规则库..."
if [ ! -d "/tmp/awesome-cursorrules" ]; then
    git clone https://github.com/PatrickJS/awesome-cursorrules.git /tmp/awesome-cursorrules
fi

# ============================================
# 3. 安装第三方技能（可选但推荐）
# ============================================
echo "📦 安装第三方技能..."

# Vue 3 官方技能
if command -v npx &> /dev/null; then
    npx skills add vuejs-ai/skills 2>/dev/null || echo "⚠️ vuejs-ai/skills 安装失败，跳过"
    npx skills add antfu/skills 2>/dev/null || echo "⚠️ antfu/skills 安装失败，跳过"
else
    echo "⚠️ npx 不可用，跳过第三方技能安装"
fi

# Docker Compose 模板
git clone https://github.com/docker/awesome-compose.git /tmp/awesome-compose 2>/dev/null || echo "⚠️ awesome-compose 已存在"

# PostgreSQL 参考
git clone --depth 1 https://github.com/supabase/supabase.git /tmp/supabase 2>/dev/null || echo "⚠️ supabase 已存在"

echo "✅ 技能和规则安装完成！"
echo ""
echo "📁 技能目录: ~/.openclaw/skills"
echo "📁 规则库: /tmp/awesome-cursorrules"
echo "📁 Docker 模板: /tmp/awesome-compose"
echo ""
echo "下一步：运行 ./setup-project-rules.sh 将规则复制到项目中"
```

### 2. 项目规则安装脚本

创建项目级规则文件：

```bash
#!/bin/bash
# setup-project-rules.sh - 在项目目录中运行

echo "📝 设置项目级规则..."

# 创建后端规则
mkdir -p backend
cat > backend/.cursorrules << 'EOF'
# Django 项目优化规则

## 技术栈
- Python 3.11+
- Django 4.2+
- Django REST Framework
- PostgreSQL 15+
- Redis
- Docker

## 代码审查重点
- [ ] 业务逻辑是否在 services 层
- [ ] 是否有 N+1 查询
- [ ] 是否使用了适当的数据库索引
- [ ] API 是否有适当的缓存
- [ ] 错误处理是否完善

## 优化优先级
1. 数据库查询优化（影响最大）
2. 代码结构重构（长期收益）
3. 缓存策略（性能提升）
4. 安全加固（必要保障）

## 代码规范
1. 使用 ViewSets 替代函数视图
2. 业务逻辑放在 services.py
3. 模型保持精简，复杂逻辑用 Service
4. 使用 select_related/prefetch_related 避免 N+1
5. 所有 API 响应时间目标 < 200ms

## 禁止事项
- 不要在 views 中写复杂业务逻辑
- 不要使用原始 SQL（除非必要）
- 不要在循环中查询数据库
- 不要提交敏感信息到 Git
- 不要使用过时的依赖

## 性能规则
- 使用 Django Debug Toolbar 分析查询
- 外键字段必须加 db_index=True
- 频繁查询的字段组合使用复合索引
- API 响应使用缓存（Redis）
- 大数据查询使用分页

## 安全规则
- 验证所有用户输入
- 使用 JWT 认证
- 设置适当的限流
- 定期更新依赖
EOF

# 创建前端规则
mkdir -p frontend
cat > frontend/.cursorrules << 'EOF'
# Vue 3 项目优化规则

## 技术栈
- Vue 3.4+ (Composition API)
- TypeScript 5.0+
- Vite 5.0+
- Element Plus
- Pinia
- Vue Router 4

## 代码审查重点
- [ ] 是否使用 Composition API (<script setup>)
- [ ] 是否有可复用逻辑提取为 composables
- [ ] API 调用是否统一封装在 api/ 目录
- [ ] 类型定义是否完善（无 any）
- [ ] 组件是否过大（超过300行需拆分）

## 优化优先级
1. 提取可复用逻辑到 composables/
2. 统一 API 层（api/client.ts）
3. Pinia store 模块化
4. 组件拆分和懒加载
5. 性能优化（虚拟列表等）

## 代码规范
1. 必须使用 <script setup lang="ts">
2. 响应式数据使用 ref() > reactive()
3. 异步操作使用 async/await
4. 组件名使用 PascalCase
5. composables 使用 useXxx 命名

## 目录规范
```
src/
├── api/           # API 请求层
├── components/    # 组件（common/ + business/）
├── composables/   # 组合式函数
├── layouts/       # 布局组件
├── router/        # 路由
├── stores/        # Pinia 状态管理
├── types/         # TypeScript 类型
├── utils/         # 工具函数
└── views/         # 页面
```

## 禁止事项
- 不要使用 Options API
- 不要在组件中直接调用 axios
- 不要使用 any 类型
- 不要重复定义相同接口
- 不要在模板中写复杂逻辑

## 性能规则
- 路由使用懒加载
- 大数据量使用虚拟列表
- 图片使用懒加载
- 避免不必要的重渲染
- 构建产物优化（分包、压缩）
EOF

# 复制通用规则（如果 awesome-cursorrules 已克隆）
if [ -d "/tmp/awesome-cursorrules" ]; then
    echo "📋 复制通用规则..."
    
    # Django 规则
    if [ -d "/tmp/awesome-cursorrules/rules/python-django-best-practices-cursorrules-prompt-file" ]; then
        cp "/tmp/awesome-cursorrules/rules/python-django-best-practices-cursorrules-prompt-file/.cursorrules" \
           backend/.cursorrules.general 2>/dev/null || true
    fi
    
    # Vue3 规则
    if [ -d "/tmp/awesome-cursorrules/rules/vue3-composition-api-cursorrules-prompt-file" ]; then
        cp "/tmp/awesome-cursorrules/rules/vue3-composition-api-cursorrules-prompt-file/.cursorrules" \
           frontend/.cursorrules.general 2>/dev/null || true
    fi
    
    # TypeScript 规则
    if [ -d "/tmp/awesome-cursorrules/rules/typescript-best-practices-cursorrules-prompt-file" ]; then
        cp "/tmp/awesome-cursorrules/rules/typescript-best-practices-cursorrules-prompt-file/.cursorrules" \
           frontend/.cursorrules.ts 2>/dev/null || true
    fi
fi

echo "✅ 项目规则设置完成！"
echo ""
echo "📄 后端规则: backend/.cursorrules"
echo "📄 前端规则: frontend/.cursorrules"
```

### 3. 手动安装步骤

如果不想使用脚本，可以手动安装：

#### 步骤1：创建技能目录

```bash
mkdir -p ~/.openclaw/skills
```

#### 步骤2：创建核心技能文件

复制上面脚本中的4个技能文件内容：
- `django-optimizer.md`
- `vue-optimizer.md`
- `docker-optimizer.md`
- `postgres-optimizer.md`

#### 步骤3：克隆规则库

```bash
# 克隆 Cursor 规则库
git clone https://github.com/PatrickJS/awesome-cursorrules.git /tmp/awesome-cursorrules

# 克隆 Docker Compose 模板
git clone https://github.com/docker/awesome-compose.git /tmp/awesome-compose

# 克隆 PostgreSQL 参考
git clone --depth 1 https://github.com/supabase/supabase.git /tmp/supabase
```

#### 步骤4：安装第三方技能（可选）

```bash
# Vue 3 技能
npx skills add vuejs-ai/skills

# Antfu 技能（Vite/Nuxt 专家）
npx skills add antfu/skills
```

#### 步骤5：创建项目规则文件

在项目根目录创建：
- `backend/.cursorrules`
- `frontend/.cursorrules`

内容参考上面的脚本。

### 4. 精简技能配置

```markdown
<!-- ~/.openclaw/skills/django-optimizer.md -->

You are a Django optimization expert.

Focus on:
- Code structure improvements
- Query optimization (N+1 detection)
- Performance tuning
- Security hardening

When optimizing:
1. Analyze existing code first
2. Identify bottlenecks
3. Propose incremental changes
4. Provide before/after comparisons
```

```markdown
<!-- ~/.openclaw/skills/vue-optimizer.md -->

You are a Vue 3 optimization expert.

Focus on:
- Component refactoring
- Performance optimization
- Type safety improvements
- Code organization

When optimizing:
1. Check current component structure
2. Identify reusable logic
3. Extract composables
4. Improve type definitions
```

### 5. 项目级规则文件

#### backend/.cursorrules

```markdown
# Django 项目优化规则

## 代码审查重点
- [ ] 业务逻辑是否在 services 层
- [ ] 是否有 N+1 查询
- [ ] 是否使用了适当的数据库索引
- [ ] API 是否有适当的缓存
- [ ] 错误处理是否完善

## 优化优先级
1. 数据库查询优化（影响最大）
2. 代码结构重构（长期收益）
3. 缓存策略（性能提升）
4. 安全加固（必要保障）

## 禁止事项
- 不要在 views 中写复杂业务逻辑
- 不要使用原始 SQL（除非必要）
- 不要在循环中查询数据库
- 不要提交敏感信息到 Git
```

#### frontend/.cursorrules

```markdown
# Vue 3 项目优化规则

## 代码审查重点
- [ ] 是否使用 Composition API
- [ ] 是否有可复用逻辑提取为 composables
- [ ] API 调用是否统一封装
- [ ] 类型定义是否完善
- [ ] 组件是否过大（超过300行需拆分）

## 优化优先级
1. 提取可复用逻辑（composables）
2. 统一 API 层
3. 组件拆分
4. 性能优化（懒加载、虚拟列表）

## 禁止事项
- 不要使用 Options API
- 不要在组件中直接调用 axios
- 不要使用 any 类型
- 不要重复定义相同接口
```

---

## 优化检查清单

### 后端检查清单

- [ ] 业务逻辑已提取到 services 层
- [ ] 所有模型已添加适当索引
- [ ] N+1 查询已修复（使用 select_related/prefetch_related）
- [ ] API 响应时间 < 200ms（P95）
- [ ] 已配置适当的缓存策略
- [ ] 数据库连接池已配置
- [ ] 静态文件使用 WhiteNoise
- [ ] 日志配置完善
- [ ] 健康检查端点已添加
- [ ] Dockerfile 使用多阶段构建
- [ ] 容器以非 root 用户运行

### 前端检查清单

- [ ] 所有组件使用 Composition API + <script setup>
- [ ] API 调用统一封装在 api/ 目录
- [ ] 可复用逻辑已提取为 composables
- [ ] Pinia store 已模块化
- [ ] 路由使用懒加载
- [ ] 大数据量列表使用虚拟列表
- [ ] TypeScript 类型定义完善
- [ ] 构建产物已优化（分包、压缩）
- [ ] 无 console.log 残留（生产环境）

### 部署检查清单

- [ ] Docker Compose 配置了健康检查
- [ ] 资源限制已设置（CPU/内存）
- [ ] Nginx 配置了 Gzip 压缩
- [ ] Nginx 配置了限流
- [ ] SSL/TLS 已配置
- [ ] 静态文件缓存已配置
- [ ] 日志轮转已配置
- [ ] 数据库备份策略已制定
- [ ] 环境变量未提交到 Git
- [ ] 敏感信息使用 secrets 管理

---

## 优化流程建议

```
1. 诊断阶段（1-2天）
   ├── 运行诊断命令
   ├── 识别性能瓶颈
   └── 制定优化计划

2. 后端优化（3-5天）
   ├── 代码结构重构
   ├── 数据库查询优化
   ├── 缓存策略实现
   └── 安全配置加固

3. 前端优化（2-3天）
   ├── API 层统一
   ├── Composables 提取
   ├── 组件优化
   └── 构建优化

4. 部署优化（2-3天）
   ├── Dockerfile 优化
   ├── Docker Compose 配置
   ├── Nginx 配置
   └── 监控配置

5. 验证阶段（1-2天）
   ├── 性能测试
   ├── 安全扫描
   └── 文档更新
```

---

## 总结

本指南整合了两种方案的优点：

1. **精简理念** - 避免过度工程化，聚焦核心优化点
2. **生产实践** - 提供完整的配置示例和检查清单
3. **渐进优化** - 可在现有项目基础上逐步实施
4. **可验证** - 每个优化点都有明确的验证方式

按此指南优化后，项目将获得：
- 更好的代码结构和可维护性
- 显著提升的性能
- 更安全的部署配置
- 更高效的开发体验
