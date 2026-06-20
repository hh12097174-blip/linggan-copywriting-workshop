# 灵感文案工坊

灵感文案工坊是一套面向内容创作场景的 AI 写作系统，包含 Vue 前端、Java 后端和数据库初始化脚本。项目支持用户登录、文章创作、历史记录、会员配额和多种内容生成能力。

## 技术栈

- 前端：Vue 3、Vite、TypeScript、Ant Design Vue、Pinia、Axios
- 后端：Java 21、Maven、Spring Boot 3、MyBatis-Flex、MySQL、Redis、Spring AI Alibaba
- 数据库：MySQL
- 接口文档：Knife4j

## 目录说明

```text
frontend/                 前端项目
src/main/java/            Java 后端源码
src/main/resources/       后端配置文件
sql/                      数据库脚本
pom.xml                   Maven 配置
Dockerfile                后端镜像配置
docker-compose.yml        容器编排配置
```

本仓库只保留 Java 版后端作为主要后端实现，Go 和 Python 版本后端不纳入提交。

## 本地运行

### 1. 初始化数据库

在 MySQL 中创建数据库后，执行 `sql/create_table.sql`。

### 2. 配置后端

复制配置示例文件：

```bash
cp src/main/resources/application-local.yml.example src/main/resources/application-local.yml
```

然后在 `application-local.yml` 中填写本地数据库、Redis 和 AI 服务密钥等配置。该文件已加入 `.gitignore`，不会提交到 GitHub。

### 3. 启动后端

```bash
mvn spring-boot:run
```

后端默认端口为 `8567`，接口统一前缀为 `/api`。

### 4. 启动前端

```bash
cd frontend
npm install
npm run dev
```

前端默认访问地址为 `http://localhost:5173`。

## 构建

后端构建：

```bash
mvn package
```

前端构建：

```bash
cd frontend
npm run build
```

## 上传前注意

- 不要提交 `.env`、`application-local.yml`、`node_modules/`、`target/`、`frontend/dist/` 等本地文件或构建产物。
- 公开配置文件中不要写真实 API Key、数据库密码、支付密钥或云服务密钥。
- 如果需要上传到 GitHub，建议先执行一次前端构建和后端启动检查。