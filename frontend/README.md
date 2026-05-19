# Huji Bar - Frontend

React 18 + Vite + TypeScript 前端应用

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

应用将在 `http://localhost:3000` 启动

### 生产构建

```bash
npm run build
npm run preview
```

## 📚 项目结构

```
src/
├── components/      # React 组件
├── pages/           # 页面
├── hooks/           # 自定义 Hooks
├── services/        # API 服务
├── store/           # 状态管理 (Zustand)
├── styles/          # 样式文件
├── types/           # TypeScript 类型
├── utils/           # 工具函数
├── App.tsx          # 主组件
└── main.tsx         # 入口文件
```

## 🔧 环境变量

创建 `.env` 文件：

```env
VITE_API_URL=http://localhost:5000/api/v1
```

## 🧪 测试

```bash
# 运行所有测试
npm run test

# 使用 UI 运行
npm run test:ui

# 查看覆盖率
npm run test:coverage
```

## 🎨 代码风格

```bash
# 检查代码
npm run lint

# 修复代码
npm run lint:fix

# 格式化代码
npm run format
```

## 📦 构建

```bash
npm run build
```

编译后的代码在 `dist/` 目录

## 🐳 Docker

```bash
docker build -t huji-bar-frontend .
docker run -p 3000:3000 huji-bar-frontend
```

## 📖 更多信息

- [API 文档](../docs/API.md)
- [项目结构](../docs/PROJECT_STRUCTURE.md)
- [贡献指南](../CONTRIBUTING.md)
