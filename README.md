# LLM 应用开发学习仓库

## 项目简介

这是一个专注于 LLM（大语言模型）应用开发的学习仓库。作为 Java 程序员转型 AI 开发工程师的学习路径，本仓库记录了从 API 基础调用到复杂 Agent 系统的完整学习过程。

## 学习目标

### 3个月目标
- 掌握 LLM API 调用基础
- 熟练使用 Prompt Engineering 技术
- 能够构建基于 RAG 的知识问答系统
- 掌握 LangChain/LangGraph 框架使用
- 完成至少 2 个综合项目

### 6个月目标
- 深入理解 LLM 应用架构设计
- 掌握模型微调和评估技术
- 能够独立设计和实现企业级 LLM 应用
- 建立完整的 AI 开发工具链
- 具备 AI 开发工程师岗位所需的核心技能

## 技术栈

### 核心框架
- **LangChain**: LLM 应用开发框架
- **LangGraph**: 基于图的 Agent 编排框架
- **FastAPI**: 高性能 Web API 框架

### 向量数据库
- **ChromaDB**: 轻量级向量数据库
- **Sentence Transformers**: 文本向量化模型

### 模型服务
- **DeepSeek**: 深度求索模型
- **MiniMax**: MiniMax 模型
- **GLM**: 智谱 AI 模型
- **小米模型**: 小米 AI 模型

### 开发工具
- **Python 3.9+**: 主要开发语言
- **Git**: 版本控制
- **VS Code**: 开发环境

## 学习进度

- [ ] 第1周：API 调用基础
- [ ] 第2周：Prompt 工程
- [ ] 第3周：结构化输出
- [ ] 第4周：FastAPI 基础
- [ ] 第5周：RAG 基础
- [ ] 第6周：RAG 进阶
- [ ] 第7周：LangChain
- [ ] 第8周：Tool Calling
- [ ] 第9周：LangGraph
- [ ] 第10周：评估体系
- [ ] 第11周：综合项目（一）
- [ ] 第12周：综合项目（二）

## 学习路线

本仓库基于 [Open LLM App Roadmap](https://github.com/reminder2021/open-llm-app-roadmap) 学习路线进行学习。该路线提供了从基础到高级的 LLM 应用开发完整指南。

## 目录结构说明

```
learning/
├── README.md                    # 项目介绍（本文件）
├── .gitignore                   # Git 忽略文件配置
├── requirements.txt             # Python 依赖包列表
├── week-01-api-basics/          # 第1周：API 调用基础
│   └── README.md               # 本周学习指南
├── week-02-prompt-engineering/  # 第2周：Prompt 工程
│   └── README.md               # 本周学习指南
├── week-03-structured-output/   # 第3周：结构化输出
│   └── README.md               # 本周学习指南
├── week-04-fastapi/             # 第4周：FastAPI 基础
│   └── README.md               # 本周学习指南
├── week-05-rag-basics/          # 第5周：RAG 基础
│   └── README.md               # 本周学习指南
├── week-06-rag-advanced/        # 第6周：RAG 进阶
│   └── README.md               # 本周学习指南
├── week-07-langchain/           # 第7周：LangChain
│   └── README.md               # 本周学习指南
├── week-08-tool-calling/        # 第8周：Tool Calling
│   └── README.md               # 本周学习指南
├── week-09-langgraph/           # 第9周：LangGraph
│   └── README.md               # 本周学习指南
├── week-10-evaluation/          # 第10周：评估体系
│   └── README.md               # 本周学习指南
├── projects/                    # 综合项目目录
│   └── README.md               # 项目说明
└── docs/
    └── learning-log.md          # 学习记录
```

## 使用说明

### 环境准备

1. 克隆仓库
```bash
git clone https://github.com/reminder2021/learning.git
cd learning
```

2. 创建虚拟环境
```bash
python -m venv venv
source venv/bin/activate  # macOS/Linux
# 或 venv\Scripts\activate  # Windows
```

3. 安装依赖
```bash
pip install -r requirements.txt
```

4. 配置环境变量
```bash
cp .env.example .env
# 编辑 .env 文件，填入你的 API 密钥
```

### 学习建议

1. **按周学习**: 每周专注于一个主题，完成对应的学习任务
2. **动手实践**: 每个知识点都要编写代码进行实践
3. **记录笔记**: 在每个 week 目录的 README.md 中记录学习笔记
4. **完成项目**: 在 projects 目录中完成综合项目
5. **定期回顾**: 每周回顾上周内容，巩固知识点

## 学习资源

- [Open LLM App Roadmap](https://github.com/reminder2021/open-llm-app-roadmap) - 学习路线
- [LangChain 官方文档](https://python.langchain.com/) - LangChain 框架文档
- [FastAPI 官方文档](https://fastapi.tiangolo.com/) - FastAPI 框架文档
- [OpenAI API 文档](https://platform.openai.com/docs/) - OpenAI API 参考

## 贡献指南

这是一个个人学习仓库，欢迎提出建议和改进意见。

## 许可证

本项目采用 MIT 许可证。