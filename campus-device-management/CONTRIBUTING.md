# 开发贡献指南

感谢您对智能校园设备管理系统的关注！以下是参与开发的指南。

## 开发环境搭建

### 前置要求

- JDK 11+
- Node.js 16+
- MySQL 8.0+
- Maven 3.6+

### 步骤

1. **Fork 并克隆项目**

```bash
git clone <your-fork-url>
cd campus-device-management
```

2. **配置环境变量**

```bash
cp .env.example .env
# 编辑 .env 填入本地数据库信息
```

3. **初始化数据库**

```bash
mysql -u root -p < sql/init.sql
```

4. **启动后端**

```bash
cd backend
mvn spring-boot:run
```

5. **启动前端**

```bash
cd frontend
npm install
npm run dev
```

## 代码规范

### 后端

- 遵循 Java 编码规范
- Controller 方法使用 `@Log` 注解记录操作日志
- 业务异常使用 `BusinessException` 抛出
- 接口返回统一使用 `Result<T>` 包装
- 数据库字段使用下划线命名，Java 属性使用驼峰命名

### 前端

- 使用 Vue 3 Composition API
- 组件文件使用 PascalCase 命名
- API 请求统一通过 `src/api/request.js` 封装的 Axios 实例发送
- 路由使用懒加载 `() => import(...)` 方式引入组件

## 提交规范

使用清晰的提交信息，建议格式：

```
feat: 添加设备导出功能
fix: 修复设备列表分页问题
docs: 更新部署文档
refactor: 重构用户服务层
```

## 分支管理

- `main` — 稳定发布分支
- `dev` — 开发分支
- `feature/*` — 功能分支
- `fix/*` — 修复分支

## 提交 Pull Request

1. 从 `main` 创建功能分支
2. 完成开发并确保代码可正常构建
3. 提交 Pull Request 至 `main` 分支
4. 等待代码审查
