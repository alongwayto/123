# 架构设计文档

## 系统架构

智能校园设备管理系统采用前后端分离架构，后端基于 Spring Boot，前端基于 Vue 3。

```
┌─────────────────────────────────────────────────────┐
│                    Nginx / CDN                       │
│               (反向代理 + 静态资源)                    │
├─────────────────┬───────────────────────────────────┤
│   Frontend      │          Backend                   │
│   Vue 3 SPA     │     Spring Boot 2.7                │
│   Element Plus  │     Spring Security + JWT          │
│   Pinia         │     MyBatis + PageHelper           │
│   Axios         │     AOP Logging                    │
│   ECharts       │     Swagger / Springfox            │
├─────────────────┴───────────────────────────────────┤
│                     MySQL 8.0                        │
└─────────────────────────────────────────────────────┘
```

## 后端分层

| 层级 | 包路径 | 职责 |
|------|--------|------|
| Controller | `com.campus.device.controller` | REST API 接口，接收请求、参数校验 |
| Service | `com.campus.device.service` | 业务逻辑层（接口 + 实现） |
| DAO/Mapper | `com.campus.device.dao` | 数据访问层，MyBatis Mapper |
| Model | `com.campus.device.model` | 实体类（entity）和 DTO |
| Config | `com.campus.device.config` | 配置类（Security、CORS、Swagger 等） |
| Security | `com.campus.device.security` | JWT 工具类和认证过滤器 |
| Aspect | `com.campus.device.aspect` | AOP 切面（操作日志记录） |
| Exception | `com.campus.device.exception` | 全局异常处理和统一响应类 |

## 前端结构

| 目录 | 职责 |
|------|------|
| `src/api/` | API 请求模块（Axios 封装 + 各模块接口） |
| `src/router/` | 路由配置（含懒加载和导航守卫） |
| `src/stores/` | Pinia 状态管理 |
| `src/views/` | 页面视图组件 |

## 安全设计

1. **认证**：使用 JWT Token 进行无状态认证
2. **授权**：基于角色的访问控制（ROLE_ADMIN、ROLE_MAINTAINER、ROLE_USER）
3. **密码存储**：BCrypt 加密
4. **CORS**：通过 CorsConfig 配置跨域策略
5. **敏感信息**：通过环境变量注入，不硬编码在配置文件中

## 数据库设计

主要数据表：

| 表名 | 说明 |
|------|------|
| `role` | 角色表 |
| `user` | 用户表 |
| `user_profile` | 用户档案表 |
| `device_type` | 设备类型表 |
| `device` | 设备表 |
| `fault_record` | 故障记录表 |
| `operation_log` | 操作日志表 |
| `login_record` | 登录记录表 |

## 部署架构

支持以下部署方式：

1. **开发环境**：本地 MySQL + Maven + npm dev server
2. **Docker 部署**：docker-compose 一键启动（MySQL + Backend + Frontend/Nginx）
3. **生产环境**：JAR 包 + Nginx 反向代理 + systemd 服务管理
