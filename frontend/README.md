# 前端项目

这是灵感文案工坊的前端工程，基于 Vue 3、Vite、TypeScript 和 Ant Design Vue 构建。

## 环境要求

- Node.js 22+
- npm

## 常用命令

```bash
npm install
npm run dev
npm run build
npm run format
npm run lint
```

## 配置说明

前端请求地址配置位于 `src/config/env.ts`。本地开发时默认通过 Vite 代理访问后端接口。

## 目录结构

```text
src/
├── api/           API 接口定义
├── assets/        静态资源
├── components/    公共组件
├── config/        配置文件
├── layouts/       布局组件
├── pages/         页面组件
├── router/        路由配置
├── stores/        状态管理
└── utils/         工具函数
```