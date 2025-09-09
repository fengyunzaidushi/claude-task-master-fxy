# Task Master AI 小白完全使用指南

欢迎来到 Task Master AI！这是一个专为AI辅助开发设计的智能任务管理系统。本指南将从零开始，带你掌握这个强大工具的使用方法。

## 📖 目录

1. [什么是 Task Master AI？](#什么是-task-master-ai)
2. [安装和环境准备](#安装和环境准备)
3. [基础概念和术语](#基础概念和术语)
4. [快速上手 - 你的第一个项目](#快速上手---你的第一个项目)
5. [核心功能详解](#核心功能详解)
6. [常用命令详解](#常用命令详解)
7. [进阶使用技巧](#进阶使用技巧)
8. [与AI编辑器集成](#与ai编辑器集成)
9. [实际项目案例](#实际项目案例)
10. [常见问题解答](#常见问题解答)
11. [故障排除指南](#故障排除指南)

---

## 什么是 Task Master AI？

### 🎯 简单理解

想象你正在开发一个网站或应用程序。传统方式下，你可能会：
- 在纸上写下要做的事情
- 使用Excel表格记录任务
- 在脑子里记住哪些事情要先做、哪些要后做

Task Master AI 是一个**智能任务管家**，它可以：
- 📝 **自动分解复杂任务** - 告诉它你要做什么，它帮你分解成具体步骤
- 🤖 **AI智能建议** - 基于你的项目内容，智能建议下一步该做什么
- 🔗 **管理任务依赖** - 自动识别哪些任务必须先完成，哪些可以并行进行
- 📊 **进度跟踪** - 实时了解项目进展情况
- 🎯 **与AI编辑器协作** - 在Cursor、Claude Code等编辑器中无缝使用

### 🌟 核心优势

- **零学习成本** - 用自然语言描述你想做什么就行
- **AI驱动** - 支持多种AI模型（Claude、GPT、Gemini等）
- **灵活适应** - 适用于任何规模的项目，从个人项目到团队协作
- **编辑器集成** - 与主流AI编辑器深度集成

---

## 安装和环境准备

### 📋 系统要求

- **Node.js** 18.0.0 或更高版本
- **npm** 或 **yarn** 包管理器
- 至少一个AI服务的API密钥（见下文）

### 🚀 安装步骤

#### 方法1：全局安装（推荐新手）

```bash
# 安装 Task Master AI
npm install -g task-master-ai

# 验证安装
task-master --version
```

#### 方法2：项目本地安装

```bash
# 在你的项目目录中
npm install task-master-ai

# 使用 npx 运行
npx task-master --version
```

### 🔑 获取API密钥

Task Master AI 使用AI服务来提供智能建议。你需要至少一个API密钥：

#### 推荐组合（新手友好）：
1. **Anthropic Claude**（主要模型）- 最智能的任务分析
2. **Perplexity**（研究模型）- 获取最新技术信息

#### 如何获取API密钥：

**Anthropic Claude（推荐）：**
1. 访问 [console.anthropic.com](https://console.anthropic.com)
2. 注册账号并登录
3. 点击 "Get API Keys"
4. 创建新的API密钥
5. 复制密钥（类似：`sk-ant-...`）

**OpenAI（备选）：**
1. 访问 [platform.openai.com](https://platform.openai.com)
2. 注册并登录
3. 进入 API Keys 页面
4. 创建新密钥
5. 复制密钥（类似：`sk-proj-...`）

**Perplexity（研究功能）：**
1. 访问 [perplexity.ai](https://perplexity.ai)
2. 注册Pro账户
3. 获取API访问权限
4. 复制API密钥

### 🔧 环境配置

创建环境变量文件 `.env`：

```bash
# 在你的项目根目录创建 .env 文件
touch .env
```

在 `.env` 文件中添加你的API密钥：

```env
# 主要模型（必需，至少选择一个）
ANTHROPIC_API_KEY=你的Claude密钥
OPENAI_API_KEY=你的OpenAI密钥
GOOGLE_API_KEY=你的Google密钥

# 研究模型（推荐）
PERPLEXITY_API_KEY=你的Perplexity密钥

# 其他可选模型
GROQ_API_KEY=你的Groq密钥
MISTRAL_API_KEY=你的Mistral密钥
```

**⚠️ 安全提醒：**
- 永远不要把 `.env` 文件提交到Git仓库
- 在 `.gitignore` 中添加 `.env`

---

## 基础概念和术语

### 📚 核心概念

#### 1. **PRD（Product Requirements Document）- 产品需求文档**
- **什么是PRD？** 就像是给AI看的"说明书"，描述你想做什么
- **格式：** 普通文本，用自然语言描述
- **例子：** "我想创建一个个人博客网站，包括首页、文章列表、文章详情页和关于我页面"

#### 2. **任务（Task）**
- **主任务：** 大的功能模块，如"创建用户认证系统"
- **子任务：** 具体的实施步骤，如"设计登录页面"、"实现密码验证"
- **任务状态：**
  - `pending` - 待开始
  - `in-progress` - 进行中
  - `done` - 已完成
  - `blocked` - 被阻塞
  - `deferred` - 延期

#### 3. **任务ID和层级**
```
1 - 主任务1
  1.1 - 子任务1
  1.2 - 子任务2
    1.2.1 - 子子任务1
2 - 主任务2
  2.1 - 子任务1
```

#### 4. **任务依赖**
- 某些任务必须在其他任务完成后才能开始
- 例如：必须先"设计数据库"才能"实现用户注册"

#### 5. **标签系统（Tags）**
- 将不同上下文的任务分开管理
- 例如：`master`（主分支）、`feature-auth`（认证功能）

---

## 快速上手 - 你的第一个项目

<function_calls>
<invoke name="TodoWrite">
<parameter name="todos">[{"id": "1", "content": "\u521b\u5efa\u5c0f\u767d\u4f7f\u7528\u6307\u5357\u7684\u5927\u7eb2\u548c\u7ed3\u6784", "status": "completed"}, {"id": "2", "content": "\u7f16\u5199\u5b89\u88c5\u548c\u73af\u5883\u51c6\u5907\u90e8\u5206", "status": "completed"}, {"id": "3", "content": "\u7f16\u5199\u57fa\u7840\u6982\u5ff5\u548c\u672f\u8bed\u89e3\u91ca", "status": "completed"}, {"id": "4", "content": "\u7f16\u5199\u5feb\u901f\u4e0a\u624b\u6559\u7a0b\uff08\u7b2c\u4e00\u4e2a\u9879\u76ee\uff09", "status": "in_progress"}, {"id": "5", "content": "\u7f16\u5199\u5e38\u7528\u547d\u4ee4\u8be6\u89e3", "status": "pending"}, {"id": "6", "content": "\u7f16\u5199\u8fdb\u9636\u4f7f\u7528\u6280\u5de7", "status": "pending"}, {"id": "7", "content": "\u7f16\u5199\u5e38\u89c1\u95ee\u9898\u548c\u6545\u969c\u6392\u9664", "status": "pending"}, {"id": "8", "content": "\u6dfb\u52a0\u5b9e\u9645\u4f7f\u7528\u793a\u4f8b\u548c\u6700\u4f73\u5b9e\u8df5", "status": "pending"}]