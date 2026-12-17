# 在线商城系统（Shop）

基于 Spring Boot + MyBatis + Thymeleaf + Layui 的在线商城示例项目，包含前台商城与后台管理两部分。

## 功能

### 前台商城

- 用户注册、登录、退出（基于 Session 与登录拦截器）
- 首页轮播、商品分类、商品列表、商品详情
- 购物车：加入购物车、增减数量、勾选结算、删除
- 订单结算：选择收货地址、提交订单、查看订单
- 支付宝当面付（沙箱）：预下单生成支付二维码，查询支付状态并通过异步回调更新订单
- 个人中心：基本资料、修改密码、头像上传、收货地址管理、我的订单

### 管理后台

- 管理员登录（用户名为 `admin` 的账号会进入后台）
- 分类管理、商品管理（含图片上传）、订单管理、用户管理
- 基于 Layui 的后台界面，上传的图片通过 `easyfile/**` 静态资源路径访问

## 技术栈

- Java 8
- Spring Boot 2.6.6、Spring MVC
- MyBatis 2.2.2（XML Mapper）
- MySQL 8（`mysql-connector-java` 8.0.28）
- Thymeleaf 模板引擎
- Layui、jQuery、Bootstrap
- 支付宝 SDK（当面付）、Hutool（二维码 / 工具类）、ZXing

## 目录结构

```text
src/
  main/
    java/com/article/sys/
      SysApplication.java     启动类
      bean/                   实体类
      controller/             页面与接口控制器
      dao/                    数据访问接口
      service/                业务逻辑
      config/                 WebMVC 配置与静态资源映射
      interceptor/            登录拦截器
      util/                   支付、二维码、加密等工具类
    resources/
      application.yml         数据库与 MyBatis 配置
      mapper/                 MyBatis XML 映射文件
      templates/              Thymeleaf 页面（system/ 为前台页面）
      static/                 Layui、Bootstrap、图片等静态资源
mvnw / mvnw.cmd              Maven Wrapper
pom.xml                      Maven 依赖配置
```

## 快速开始

### 环境要求

- JDK 8+
- Maven 3.6+（或直接使用项目自带的 Maven Wrapper）
- MySQL 8

### 1. 初始化数据库

创建数据库 `shop`，并根据实体类（`src/main/java/com/article/sys/bean`）与 MyBatis 映射文件（`src/main/resources/mapper/*.xml`）创建所需数据表。

> 仓库未附带建表 SQL 文件，需要自行准备表结构与初始数据（至少包含用户、分类、商品、购物车、订单、收货地址等表）。管理员账号用户名为 `admin`。

### 2. 修改配置

- `src/main/resources/application.yml`：修改 MySQL 地址、账号和密码（默认 `jdbc:mysql://localhost:3306/shop`，`root / 123456`）
- `src/main/java/com/article/sys/util/SYS.java`：
  - `FILE_UPLOAD_DIR`：上传文件本地保存目录（默认 `D:\upload\`），需确保目录存在且有写权限
  - 支付宝沙箱参数：`APPID`、`SELLER`、`PRIVATE_KET`、`ALIPAY_PUBLIC_KEY`
  - `NOTIFY_URL`：支付宝异步回调地址，需要公网可达（原值为临时内网穿透地址）
- `src/main/java/com/article/sys/util/PaymentUtil.java`：默认使用支付宝沙箱网关 `https://openapi-sandbox.dl.alipaydev.com/gateway.do`

### 3. 启动项目

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

默认端口为 8080，启动后可访问：

- 前台首页：<http://localhost:8080/shopping/index>
- 登录页：<http://localhost:8080/shopping/login>
- 管理后台：<http://localhost:8080/page/admin>

## 页面截图

### 登录注册

![登录注册](src/2025-03-13_11-14-13.jpg)

### 首页、商品列表

![首页、商品列表](src/2025-03-13_11-14-37.jpg)

### 二级菜单

![二级菜单](src/2025-03-13_11-14-43.jpg)

### 商品分类页面

![商品分类页面](src/2025-03-13_11-14-57.jpg)

### 购物车

![购物车](src/2025-03-13_11-15-28.jpg)

### 提交订单

![提交订单](src/2025-03-13_11-15-35.jpg)

### 扫码支付

![扫码支付](src/2025-03-13_11-15-42.jpg)

### 用户信息管理、订单管理

![用户信息管理、订单管理](src/2025-03-13_11-15-54.jpg)

### 管理员后台、分类管理、商品管理、订单管理

![管理员后台、分类管理、商品管理、订单管理](src/2025-03-13_11-16-15.jpg)

![管理员后台、分类管理、商品管理、订单管理](src/2025-03-13_11-16-18.jpg)

## 说明

- 支付相关私钥与支付宝公钥目前直接写在 `SYS.java` 中，公开仓库使用时请替换为自己的沙箱配置，并避免提交真实私钥。
- 商品与分类图片上传后保存在 `SYS.FILE_UPLOAD_DIR` 指定的本地目录，通过 `/easyfile/文件名` 访问。
