# JSON-RPC From Scratch

一个基于 C++11、Muduo 和 JsonCpp 实现的轻量级 JSON-RPC 框架练习项目。

项目包含以下核心能力：

- 自定义应用层协议，完成消息封包、拆包与请求响应匹配
- 基于 `Muduo` 的客户端/服务端网络通信封装
- 消息抽象与按类型分发的 `Dispatcher`
- RPC 方法注册、参数校验与路由调用
- 服务注册与发现
- 发布订阅模型
- 同步调用、`future/promise` 异步调用与回调调用

## 目录结构

- `source/common`：抽象接口、协议、消息定义、分发器
- `source/server`：RPC 路由、注册中心、发布订阅、服务端封装
- `source/client`：请求管理、RPC 调用、服务发现、主题订阅
- `source/test`：功能测试样例
- `demo`：Muduo / future / JsonCpp 的基础练习
- `build/muduo-new`：项目运行依赖的 Muduo 头文件和动态库
- `third_party/jsoncpp-oldabi`：项目使用的 JsonCpp 依赖

## 构建说明

当前测试样例的 `makefile` 默认依赖仓库内提供的 Muduo 头文件和库：

- `build/muduo-new/include`
- `build/muduo-new/lib`

示例：

```bash
cd source/test/test2
make
```

## 说明

这个仓库主要用于整理一个从零实现轻量级 RPC 通信框架的设计与代码实践，重点在模块划分与通信流程，而不是生产环境级别的工程封装。
