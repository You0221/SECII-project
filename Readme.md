# CampusHub - 校园互助服务平台

## 📖 项目简介
CampusHub 是一个面向大学校园的互助服务平台，帮助学生发布需求、发现匹配、建立信任、完成协作。  
主要功能包括：用户管理、需求发布与浏览、订单流程管理、评价信用体系、消息通知、管理后台等。

## 👥 团队成员
| 角色         | 姓名  | 学号        |
|--------------|-----|-----------|
| 需求负责人   | 朱俊亦 | 241250042 |
| 架构负责人   | 徐志坤 | 241250038 |
| 开发负责人   | 尤一涵 | 241250104 |
| 测试负责人   | 段涵博 | 241250094 |

## 🛠 技术栈
- **前端**：Vue 3 + Vite + Pinia + Element Plus + TypeScript
- **后端**：Node.js + Express + TypeScript + Prisma
- **数据库**：MySQL
- **CI/CD**：GitHub Actions（代码检查 + 编译）

## 📁 项目结构
SECII-project/

├── frontend/ # 前端项目

├── backend/ # 后端项目

├── docs/ # 文档（需求、设计等）

├── .github/workflows/ # CI 配置

├── .gitignore

└── README.md

## 🚀 快速开始
详见 [开发环境说明](./docs/开发环境说明.md)

## 🌿 分支策略
- `main`：生产环境分支，只接受来自 `develop` 的 PR
- `develop`：开发主分支，所有 feature 分支从此切出并合并回此分支
- `feature/*`：具体功能分支，例如 `feature/user-login`
- `hotfix/*`：紧急修复分支

## 📄 许可证
待定