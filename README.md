# HTTPServer

一个基于 Muduo 网络库构建的 C++ HTTP 服务框架，支持路由、中间件、会话管理、HTTPS 和数据库连接池等功能。

## 项目概述

本项目是一个使用 Muduo 库构建的 HTTP 框架，Muduo 是一个用于高性能网络应用的 C++ 网络库。该框架旨在高效处理 HTTP 请求和响应，为构建 Web 应用程序提供基础。

### 关键组件

1. **HttpRequest 和 HttpResponse**：封装了 HTTP 请求和响应的细节。HttpRequest 处理 HTTP 方法、头部和主体内容的解析，而 HttpResponse 管理 HTTP 响应的构建，包括状态码、头部和主体内容的设置。
2. **HttpContext**：管理 HTTP 请求在处理过程中的状态，跟踪解析状态并存储 HttpRequest 对象，确保请求的完整性和一致性。
3. **HttpServer**：作为框架的核心，负责接受连接、读取请求和发送响应，使用 Muduo 库的高效事件驱动架构来处理网络通信，支持高并发和低延迟。
4. **路由和处理器**：支持根据请求路径和方法将请求路由到特定的处理器，支持动态路由和中间件功能。
5. **日志记录和错误处理**：包括日志记录功能以跟踪请求处理，并提供错误处理机制以优雅地管理异常和无效请求。
6. **会话管理**：支持用户会话的创建、维护和销毁，确保用户状态的一致性和安全性。
7. **中间件支持**：允许开发者在请求处理的各个阶段插入自定义逻辑，增强系统的灵活性和可扩展性。

### 工作原理

1. **请求解析**：传入的 HTTP 请求由 HttpContext 类解析，提取方法、路径、头部和主体，解析后的请求被传递给路由系统。
2. **路由**：根据请求路径和方法，框架将请求路由到适当的处理器。路由系统支持静态和动态路径匹配。
3. **响应生成**：处理器处理请求并生成 HttpResponse，然后将其发送回客户端。
4. **连接管理**：框架使用 Muduo 的事件驱动架构管理连接，使其能够高效地处理多个并发连接。
5. **安全通信**：通过集成 OpenSSL，框架支持 HTTPS，确保数据传输的安全性和完整性。

## 项目结构

```
├── HttpServer/                # HTTP 框架核心代码
│   ├── include/               # 头文件
│   │   ├── http/              # HTTP 协议相关（HttpRequest、HttpResponse、HttpContext、HttpServer）
│   │   ├── router/            # 路由模块（Router、RouterHandler）
│   │   ├── session/           # 会话管理（Session、SessionManager、SessionStorage）
│   │   ├── middleware/        # 中间件（Middleware、MiddlewareChain、CORS）
│   │   ├── ssl/               # HTTPS/SSL 支持（SslConfig、SslConnection、SslContext）
│   │   └── utils/             # 工具类（FileUtil、JsonUtil、MysqlUtil、数据库连接池）
│   └── src/                   # 源文件
├── WebApps/                   # 基于框架的 Web 应用示例
│   └── GomokuServer/          # 在线五子棋游戏示例
│       ├── include/           # 应用头文件
│       ├── src/               # 应用源文件
│       └── resource/          # 静态资源（HTML 页面）
├── images/                    # 图片资源
└── CMakeLists.txt             # CMake 构建配置
```

## 环境依赖

- C++17 或更高版本
- Muduo 网络库
- MySQL Connector/C++
- OpenSSL
- CMake 3.10+

## 构建与运行

```bash
mkdir build
cd build
cmake ..
make
./simple_server
```

## 功能特性

- [x] HTTP 请求解析与响应构建
- [x] 动态路由（支持 `/users/:id` 模式）
- [x] 中间件机制（支持 CORS 等）
- [x] 会话管理（支持持久化存储）
- [x] HTTPS 安全通信
- [x] 数据库连接池
- [x] WebSocket 支持（规划中）
- [x] 模板渲染（规划中）

