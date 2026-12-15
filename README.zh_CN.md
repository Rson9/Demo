# 苍穹外卖（Node.js 版）

> 基于苍穹外卖二次开发的 Node.js 全栈外卖项目，使用 Docker Compose 一键启动 MySQL、Redis 和 Nginx，开箱即用。

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.3-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker_Compose-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/Demo?style=flat-square&logo=github)](https://github.com/Rson9/Demo/commits/master)
[![Stars](https://img.shields.io/github/stars/Rson9/Demo?style=flat-square&logo=github)](https://github.com/Rson9/Demo/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/Demo?style=flat-square&logo=github)](https://github.com/Rson9/Demo/forks)

**简体中文** | [English](README.md)

## 概述

项目包含三端：微信小程序用户端、商家管理后台和 Node.js API 服务。后端基于 Express + Sequelize 连接 MySQL，使用 Redis 缓存，支持 JWT 鉴权、WebSocket 消息推送和定时任务；管理后台已打包为静态资源由 Nginx 提供服务。

## 功能特性

- **用户端**：微信小程序登录、菜品与套餐浏览、购物车、地址簿、下单与订单查询。
- **管理后台**：员工登录、分类 / 菜品 / 套餐管理、订单管理、营业数据统计、文件上传。
- **API 服务**：Express REST 接口、JWT 鉴权、MySQL 持久化、Redis 缓存。
- **WebSocket**：订单提醒等实时消息推送。
- **一键部署**：Docker Compose 编排 MySQL、Redis、Nginx，首次启动自动导入初始化 SQL。

## 技术栈

| 模块 | 技术 |
| --- | --- |
| API 服务 `api` | Node.js、Express、Sequelize、mysql2、ioredis、JWT、ws |
| 数据库 | MySQL 8.3、Redis |
| 管理后台 | 已打包静态资源（`nginx/html/bk`） |
| 用户端 | 微信小程序（`mp-weixin`） |
| 部署 | Docker Compose、Nginx |

## 环境要求

- Docker 与 Docker Compose
- Node.js 18+
- pnpm 9+
- 微信开发者工具（运行小程序端）

## 快速开始

### 1. 启动基础服务

```bash
docker compose up -d
```

首次启动会自动初始化 MySQL 数据（`mysql/init/init.sql`）。常用命令：

```bash
docker compose start       # 启动
docker compose stop        # 停止
docker compose restart     # 重启
docker compose logs        # 查看日志
docker compose down        # 删除容器
```

### 2. 启动 API 服务

```bash
cd api
pnpm install
pnpm run dev
```

API 服务监听 `http://localhost:8080`。

### 3. 访问各端

| 端 | 地址 / 方式 |
| --- | --- |
| 管理后台 | `http://localhost`（Nginx 托管，`/api/` 反向代理到管理端接口） |
| 用户端小程序 | 微信开发者工具导入 `mp-weixin` 目录 |
| API 服务 | `http://localhost:8080` |
| WebSocket | `ws://localhost:8080/ws/` |

## 配置

在 `api/.env` 中配置运行参数：

```dotenv
SECRET=your-jwt-secret
APP_ID=your-wechat-app-id
APP_SECRET=your-wechat-app-secret
UPLOAD_URL=http://localhost:8080/uploads/
```

| 变量 | 说明 |
| --- | --- |
| `SECRET` | JWT 签名密钥 |
| `APP_ID` | 微信小程序 AppID |
| `APP_SECRET` | 微信小程序 AppSecret |
| `UPLOAD_URL` | 上传文件访问地址前缀 |

数据库与 Redis 连接配置位于 `api/config/mysql.js` 和 `api/config/redis.js`。

## 项目结构

```text
api/                  Express API 服务
  config/             MySQL、Redis 配置
  controllers/        业务逻辑
  middlewares/        管理端与用户端鉴权中间件
  models/             Sequelize 数据模型
  routes/             管理端、用户端、店铺路由
  websocket/          WebSocket 推送
mysql/                MySQL 数据目录与初始化脚本
redis/                Redis 配置与数据
nginx/                Nginx 配置与管理后台静态资源
mp-weixin/            微信小程序端
docker-compose.yml    服务编排
```

## 说明

> [!WARNING]
> `docker compose` 中的 MySQL root 密码、Redis 密码以及 `api/.env` 均为本地演示配置，公网部署前请替换为强密码并妥善保管密钥。

> [!NOTE]
> 后台管理端已预构建放在 `nginx/html/bk`；修改前端源码后需要重新构建并替换该目录。首次启动 MySQL 初始化脚本只在数据目录为空时执行。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
