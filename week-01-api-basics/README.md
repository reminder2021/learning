# 第1周：API 调用基础

## 学习目标

- 理解 LLM API 的基本概念和工作原理
- 掌握使用 Python 调用各种 LLM API 的方法
- 学会处理 API 响应和错误处理
- 了解不同模型服务商的 API 差异

## 知识点列表

### 1. API 基础概念
- [ ] 什么是 RESTful API
- [ ] HTTP 请求方法（GET、POST）
- [ ] 请求头和请求体
- [ ] 响应状态码

### 2. Python HTTP 请求
- [ ] requests 库的使用
- [ ] 处理 JSON 数据
- [ ] 异常处理和重试机制

### 3. LLM API 特点
- [ ] 流式响应（Streaming）
- [ ] Token 计算和限制
- [ ] 模型参数配置

### 4. 各平台 API 调用
- [ ] DeepSeek API 调用
- [ ] MiniMax API 调用
- [ ] GLM API 调用
- [ ] 小米模型 API 调用

## 练习任务

### 基础练习
1. 使用 requests 库调用 DeepSeek API，实现简单的问答功能
2. 处理 API 返回的 JSON 数据，提取有用信息
3. 实现错误处理和重试机制

### 进阶练习
1. 实现流式响应处理，逐字输出模型回复
2. 封装一个通用的 API 调用类，支持多个模型服务商
3. 实现 Token 计数功能

### 实战项目
创建一个命令行聊天工具，支持：
- 多轮对话
- 流式输出
- 错误处理
- 对话历史保存

## 学习笔记

### 遇到的问题
（待填写）

### 解决方案
（待填写）

### 心得体会
（待填写）

## 参考资源

- [DeepSeek API 文档](https://platform.deepseek.com/api-docs)
- [MiniMax API 文档](https://www.minimaxi.com/document/overview)
- [GLM API 文档](https://open.bigmodel.cn/dev/api)
- [requests 库文档](https://docs.python-requests.org/)