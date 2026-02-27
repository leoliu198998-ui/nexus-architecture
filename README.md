# Nexus Architecture

初创团队云架构方案

## 概述

**适用场景**：团队 < 5 人 | 初创阶段 | 暂无客户 | 阿里云为主 | 未来可能迁移腾讯云 | 不出海  
**核心目标**：简单、稳定、成本可控、未来可复制

## 一句话架构

GitHub 作为控制中心 + Docker 标准化 + 阿里云 IaaS 部署

**原则**：不用云专属 PaaS，不上 K8s

## 部署架构

```
你的电脑
    │
    ▼
GitHub
    │
    ▼
GitHub Actions（构建）
    │
    ▼
Docker Registry（ACR）
    │
    ▼
阿里云 ECS（docker compose）
    │
    ├── RDS MySQL
    ├── Redis
    └── OSS
```

## 服务器资源

### ECS（主服务器）
- 规格：2 核 4G
- 存储：50GB ESSD
- 带宽：5~10 Mbps
- 系统：Ubuntu 22.04 LTS
- 预算：300-500 RMB/月

### 数据库
- RDS MySQL 8.0：1核 2G 起步，20~50GB 存储
- Redis：1GB 标准版

### 对象存储
- OSS：使用 S3 API 方式访问

## 部署流程

```
git push
    ↓
GitHub Actions
    ↓
docker build
    ↓
push 到 ACR
    ↓
SSH 到 ECS
    ↓
docker pull
    ↓
docker compose up -d
```

## 环境变量

```bash
# 数据库
DB_HOST=your-rds.mysql.rds.aliyuncs.com
DB_PORT=3306
DB_USER=your_user
DB_PASS=your_password
DB_NAME=your_database

# Redis
REDIS_HOST=your-redis.redis.rds.aliyuncs.com
REDIS_PORT=6379
REDIS_PASSWORD=your_password

# OSS
OSS_ENDPOINT=oss-cn-hangzhou.aliyuncs.com
OSS_ACCESS_KEY_ID=your_access_key
OSS_ACCESS_KEY_SECRET=your_secret_key
OSS_BUCKET=your-bucket

# 应用
APP_PORT=3000
NODE_ENV=production
JWT_SECRET=your_jwt_secret
```

## 成本估算

| 项目 | 月费用 |
|------|--------|
| ECS 2核4G | 300-500 RMB |
| RDS MySQL | 200-400 RMB |
| Redis | ~100 RMB |
| OSS | 几十元 |
| 域名 + SSL | ~50 RMB |
| **总计** | **~1000 RMB/月** |

## 技术选型

| 组件 | 选型 | 备选 |
|------|------|------|
| 代码仓库 | GitHub | GitLab |
| CI/CD | GitHub Actions | GitLab CI |
| 服务器 | 阿里云 ECS | 腾讯云 CVM |
| 容器编排 | Docker Compose | - |
| 数据库 | RDS MySQL 8 | PostgreSQL |
| 缓存 | Redis | - |
| 存储 | OSS (S3 API) | MinIO |
| 监控 | 阿里云 CloudMonitor | Prometheus |
| 反向代理 | Nginx | Traefik |

## 行动清单

### 第一阶段：基础设施（1-2 天）
- [ ] 购买阿里云 ECS、RDS、Redis、OSS
- [ ] 配置安全组和域名解析
- [ ] 创建 ACR 镜像仓库
- [ ] 配置 GitHub Secrets

### 第二阶段：CI/CD（1 天）
- [ ] 编写 Dockerfile
- [ ] 配置 GitHub Actions
- [ ] 编写 docker-compose.yml
- [ ] 首次部署测试

### 第三阶段：应用开发（持续）
- [ ] 确定技术栈
- [ ] 初始化代码仓库
- [ ] 配置环境变量
- [ ] 开发 + 部署迭代

## 原则

> 用最简单的可扩展架构，支撑未来 2~3 年成长。等真的需要复杂度时，再升级。

---

*文档版本：v1.0 | 创建时间：2026-02-27*