# 胡姬酒肆 - Huji Bar

一个现代化的社交约会平台，致力于为志同道合的人提供安全、包容的连接环境。

## 🌟 项目愿景

胡姬酒肆是一个为全球用户提供真实社交体验的平台，强调：
- **安全第一** - 多层验证和数据保护
- **包容性** - 基于兴趣和价值观的匹配
- **透明性** - 清晰的隐私政策和数据使用政策
- **社区治理** - 用户举报和内容审核机制

## 📋 技术栈

- **前端**：React 18 + TypeScript + Vite
- **后端**：Node.js + Express + TypeScript
- **数据库**：PostgreSQL
- **认证**：JWT + OAuth2
- **实时通信**：Socket.io
- **存储**：AWS S3 / MinIO
- **容器化**：Docker + Docker Compose

## 📁 项目结构

```
huji-bar/
├── backend/              # 后端应用 (Node.js + Express)
├── frontend/             # 前端应用 (React + Vite)
├── docs/                 # 文档
│   ├── API.md           # API 文档
│   ├── SECURITY.md      # 安全政策
│   ├── PROJECT_STRUCTURE.md  # 项目结构
│   └── PRIVACY.md       # 隐私政策
├── docker-compose.yml    # Docker 编排
├── SETUP.sh             # 初始化脚本
├── CONTRIBUTING.md      # 贡献指南
└── LICENSE              # MIT 许可证
```

## 🔐 核心功能

### 1. 用户管理
- ✅ 注册和登录（邮箱/手机）
- ✅ 多层身份验证（邮箱验证、手机验证、身份证验证）
- ✅ 密码重置和账户恢复
- ✅ 社交登录（Google、Facebook 等）

### 2. 个人资料
- ✅ 完整的个人资料编辑
- ✅ 照片上传和管理（仅验证用户可见）
- ✅ 兴趣和偏好设置
- ✅ 隐私级别控制

### 3. 配对和发现
- ✅ 智能推荐引擎
- ✅ 高级搜索过滤
- ✅ 点赞和相互匹配
- ✅ 匹配历史记录

### 4. 通信
- ✅ 实时消息聊天
- ✅ 消息加密
- ✅ 表情和富文本支持
- ✅ 文件分享（安全限制）

### 5. 安全和审核
- ✅ 用户举报机制
- ✅ 内容审核（自动 + 人工）
- ✅ 黑名单功能
- ✅ 账户冻结和删除

### 6. 数据保护
- ✅ HTTPS/TLS 加密传输
- ✅ 密码哈希存储（bcrypt）
- ✅ 敏感数据加密存储
- ✅ GDPR 合规（数据导出、删除权）

## 🚀 快速开始

### 前置条件
- Node.js 16+
- PostgreSQL 12+
- Docker & Docker Compose（可选）

### 环境配置

1. **克隆仓库**
```bash
git clone https://github.com/Zhustin/huji-bar.git
cd huji-bar
```

2. **后端设置**
```bash
cd backend
npm install
cp .env.example .env
# 编辑 .env 文件，填入数据库和其他配置
npm run dev      # 启动开发服务器
```

3. **前端设置**
```bash
cd frontend
npm install
cp .env.example .env
# 编辑 .env 文件，填入 API 地址
npm run dev      # 启动开发服务器 (http://localhost:3000)
```

### Docker 启动

```bash
docker-compose up -d
# 访问 http://localhost:3000
```

## 📚 文档

- [API 文档](./docs/API.md) - 完整的 API 参考
- [安全政策](./docs/SECURITY.md) - 安全实现细节
- [项目结构](./docs/PROJECT_STRUCTURE.md) - 详细的目录说明
- [隐私政策](./docs/PRIVACY.md) - 用户隐私保护

## 🔧 开发指南

### 代码规范
- TypeScript 严格模式
- ESLint + Prettier 代码格式化
- Git 提交信息规范（Conventional Commits）

### 测试
```bash
# 后端测试
cd backend
npm run test

# 前端测试
cd frontend
npm run test
```

### 构建
```bash
# 后端构建
cd backend
npm run build

# 前端构建
cd frontend
npm run build
```

## 📖 许可证

MIT License - 详见 [LICENSE](./LICENSE)

## 🤝 贡献

欢迎贡献！请遵循以下步骤：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

详见 [贡献指南](./CONTRIBUTING.md)

## 📞 支持

如有问题或建议，请：
- 提交 Issue
- 发送邮件至 support@huji-bar.com
- 查看 [FAQ](./docs/FAQ.md)

## 🔐 安全报告

发现安全漏洞？请通过以下方式负责任地披露：

📧 Email: security@huji-bar.com
🔐 PGP Key: 在仓库安全页面

---

**最后更新**：2026-05-19

**Made with ❤️ by Zhustin**
