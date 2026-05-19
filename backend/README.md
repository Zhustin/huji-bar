# Huji Bar - Backend

Node.js + Express + TypeScript 后端应用

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 环境配置

```bash
cp .env.example .env
# 编辑 .env 文件
```

### 开发模式

```bash
npm run dev
```

服务器将在 `http://localhost:5000` 启动

### 生产构建

```bash
npm run build
npm start
```

## 📚 项目结构

```
src/
├── config/          # 配置文件
├── controllers/     # 控制器
├── services/        # 业务逻辑
├── models/          # 数据模型
├── routes/          # 路由
├── middleware/      # 中间件
├── utils/           # 工具函数
├── types/           # TypeScript 类型
├── database/        # 数据库相关
└── app.ts           # 应用主文件
```

## 🔐 环境变量

参考 `.env.example` 文件配置以下变量：

- `DATABASE_URL` - PostgreSQL 连接字符串
- `REDIS_URL` - Redis 连接字符串
- `JWT_SECRET` - JWT 密钥
- `SMTP_*` - 邮件服务配置
- `S3_*` - AWS S3 配置

## 📝 API 文档

详见 [API 文档](../docs/API.md)

## 🧪 测试

```bash
# 运行所有测试
npm test

# 查看覆盖率
npm run test:coverage
```

## 📦 构建

```bash
npm run build
```

编译后的代码在 `dist/` 目录

## 🐳 Docker

```bash
docker build -t huji-bar-backend .
docker run -p 5000:5000 huji-bar-backend
```

## 📖 更多信息

- [项目结构](../docs/PROJECT_STRUCTURE.md)
- [安全指南](../docs/SECURITY.md)
- [贡献指南](../CONTRIBUTING.md)
