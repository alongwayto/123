# API 使用指南

## 概述

所有 API 接口以 `/api` 为前缀。除登录和验证码接口外，均需在请求头中携带 JWT Token。

## 认证

### 登录

```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123",
  "captchaCode": "abcd",
  "captchaKey": "uuid"
}
```

响应：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "user": { "id": 1, "username": "admin", "role": "ROLE_ADMIN" }
  }
}
```

### 携带 Token

后续请求需在 Header 中携带：

```
Authorization: Bearer <token>
```

## 统一响应格式

所有接口返回统一的 JSON 格式：

```json
{
  "code": 200,
  "message": "success",
  "data": {}
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| code | int | 状态码（200=成功，400=参数错误，401=未认证，403=无权限，500=服务端错误） |
| message | string | 提示信息 |
| data | object/array/null | 返回数据 |

## 主要接口

### 设备管理

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/devices` | 设备列表（支持分页和筛选） |
| GET | `/api/devices/{id}` | 设备详情 |
| POST | `/api/devices` | 添加设备 |
| PUT | `/api/devices/{id}` | 更新设备 |
| DELETE | `/api/devices/{id}` | 删除设备 |

### 故障管理

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/faults` | 故障记录列表 |
| POST | `/api/faults` | 上报故障 |
| PUT | `/api/faults/{id}` | 更新故障状态 |

### 用户管理

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/users` | 用户列表 |
| POST | `/api/users` | 添加用户 |
| PUT | `/api/users/{id}` | 更新用户 |
| DELETE | `/api/users/{id}` | 删除用户 |

### 统计分析

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/stats/overview` | 总览统计数据 |
| GET | `/api/stats/device-type` | 设备类型分布 |
| GET | `/api/stats/fault-trend` | 故障趋势 |

### 系统日志

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/logs` | 操作日志列表 |

## Swagger UI

开发环境启动后，可访问 Swagger UI 查看完整 API 文档：

```
http://localhost:8080/swagger-ui/index.html
```

在 Swagger 页面点击 **Authorize**，填入 `Bearer <token>` 后可直接调试接口。
