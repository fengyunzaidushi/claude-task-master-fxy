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

让我们通过一个实际例子来学习 Task Master AI。假设你想创建一个**简单的待办事项应用**。

### 🎯 目标项目
我们要创建一个包含以下功能的待办事项应用：
- 用户可以添加、删除、编辑待办事项
- 可以标记任务为完成/未完成
- 有简单的用户界面
- 使用现代前端技术

### 📝 步骤1：初始化项目

```bash
# 创建项目文件夹
mkdir my-todo-app
cd my-todo-app

# 初始化 Task Master
task-master init
```

命令执行后，你会看到一系列问题。以下是示例回答：

```
? 项目名称: My Todo App
? 项目描述: 一个简单但功能完整的待办事项管理应用
? 项目版本: 0.1.0
? 作者姓名: 你的名字
? 是否要安装依赖? Yes
? 初始化Git仓库? Yes
? 选择编辑器规则: cursor,vscode
```

### 📋 步骤2：创建PRD文件

初始化完成后，你会发现项目中创建了 `.taskmaster` 文件夹。我们需要创建一个PRD文件：

```bash
# PRD文件路径
.taskmaster/docs/prd.txt
```

在PRD文件中写入你的项目需求（用自然语言）：

```text
# 待办事项应用 PRD

## 项目概述
创建一个现代化的待办事项管理应用，帮助用户高效管理日常任务。

## 核心功能需求

### 1. 任务管理
- 用户可以添加新的待办事项
- 每个任务包括标题、描述、优先级、截止日期
- 用户可以编辑现有任务
- 用户可以删除不需要的任务
- 支持任务分类（工作、个人、学习等）

### 2. 任务状态
- 标记任务为完成/未完成
- 显示任务完成进度
- 支持任务优先级设置（高、中、低）

### 3. 用户界面
- 响应式设计，支持手机和电脑
- 现代化UI设计，使用流行的设计系统
- 直观的交互体验
- 支持深色/浅色主题切换

### 4. 数据存储
- 本地存储用户数据
- 支持数据导入导出
- 数据持久化

### 5. 技术要求
- 使用 React 作为前端框架
- 使用 TypeScript 确保代码质量
- 使用 Tailwind CSS 进行样式设计
- 使用 Vite 作为构建工具
- 包含完整的测试覆盖

## 用户体验目标
- 简单易用，新用户可以在30秒内上手
- 快速响应，任何操作不超过1秒延迟
- 美观现代的界面设计
- 跨设备同步使用体验一致
```

### 🤖 步骤3：解析PRD并生成任务

```bash
# 让AI分析你的PRD并生成具体任务
task-master parse-prd .taskmaster/docs/prd.txt
```

这个命令会：
1. 分析你的PRD内容
2. 自动生成具体的开发任务
3. 设置任务优先级和依赖关系
4. 估算任务复杂度

### 📊 步骤4：查看生成的任务

```bash
# 查看所有任务
task-master list

# 查看详细任务信息
task-master list --with-subtasks
```

你会看到类似这样的输出：

```
📋 任务列表

🎯 任务 1: 项目基础设置
   状态: pending | 优先级: high
   📝 1.1 初始化React项目结构
   📝 1.2 配置TypeScript和ESLint
   📝 1.3 设置Vite构建工具
   📝 1.4 配置Tailwind CSS

🎯 任务 2: 核心功能开发
   状态: pending | 优先级: high
   📝 2.1 创建任务数据模型
   📝 2.2 实现添加任务功能
   📝 2.3 实现编辑任务功能
   📝 2.4 实现删除任务功能
   📝 2.5 实现任务状态切换

🎯 任务 3: 用户界面设计
   状态: pending | 优先级: medium
   📝 3.1 设计应用整体布局
   📝 3.2 创建任务列表组件
   📝 3.3 创建任务输入表单
   📝 3.4 实现主题切换功能
```

### 🚀 步骤5：开始第一个任务

```bash
# 获取下一个应该做的任务
task-master next
```

系统会智能推荐：

```
🎯 建议的下一个任务:

任务 1.1: 初始化React项目结构
描述: 使用Vite创建React+TypeScript项目，配置基础项目结构

实施建议:
1. 运行 `npm create vite@latest . -- --template react-ts`
2. 安装基础依赖
3. 创建src目录结构
4. 配置基础路由

预计用时: 30-45分钟
```

### ✅ 步骤6：标记任务进度

当你开始工作时：

```bash
# 标记任务为进行中
task-master set-status --id=1.1 --status=in-progress
```

完成任务时：

```bash
# 标记任务完成
task-master set-status --id=1.1 --status=done
```

### 📝 步骤7：添加实施笔记

在开发过程中，你可以添加笔记：

```bash
# 添加实施笔记
task-master update-subtask --id=1.1 --prompt="已完成Vite项目初始化，选择了React+TypeScript模板。配置了基础的文件夹结构：components、hooks、utils、types。下一步需要安装Tailwind CSS。"
```

### 🔍 步骤8：查看具体任务详情

```bash
# 查看特定任务的详细信息
task-master show 1.1
```

输出示例：

```
📋 任务详情: 1.1

🎯 标题: 初始化React项目结构
📝 描述: 使用Vite创建React+TypeScript项目，配置基础项目结构
📊 状态: done ✅
⭐ 优先级: high
⏰ 创建时间: 2024-01-15 10:30:00

💡 实施详情:
- 使用Vite作为构建工具
- 配置TypeScript严格模式
- 设置基础项目结构
- 准备后续开发环境

📋 完成笔记:
"已完成Vite项目初始化，选择了React+TypeScript模板。配置了基础的文件夹结构..."

🔗 相关任务:
- 阻塞任务: 1.2 (配置TypeScript和ESLint)
```

### 🎉 恭喜！你已经完成了第一个Task Master项目的设置

通过这个例子，你学会了：
- ✅ 初始化Task Master项目
- ✅ 编写PRD文档
- ✅ 解析PRD生成任务
- ✅ 查看和管理任务
- ✅ 跟踪任务进度
- ✅ 添加实施笔记

---

## 核心功能详解

### 🧠 AI智能分析

Task Master 的核心优势在于AI驱动的任务管理：

#### 1. **智能任务分解**

```bash
# AI会根据你的描述自动分解复杂任务
task-master add-task --prompt="实现用户认证系统，包括登录、注册、密码重置功能" --research
```

AI会自动生成：
- 设计用户数据模型
- 实现注册API接口
- 创建登录验证逻辑  
- 设计密码重置流程
- 实现JWT token管理
- 创建前端登录表单
- 添加路由保护
- 编写单元测试

#### 2. **复杂度分析**

```bash
# 分析项目任务复杂度
task-master analyze-complexity --research
```

AI会评估：
- 每个任务的技术难度
- 预估完成时间
- 识别潜在风险点
- 建议最优实施顺序

#### 3. **智能任务扩展**

```bash
# 对现有任务进行智能扩展
task-master expand --id=2 --research
```

AI会：
- 分析任务当前状态
- 识别缺失的子任务
- 添加最佳实践建议
- 更新依赖关系

### 🔄 任务生命周期管理

#### 任务状态流转

```mermaid
graph LR
    A[pending] --> B[in-progress]
    B --> C[done]
    B --> D[blocked]
    D --> B
    A --> E[deferred]
    E --> A
    A --> F[cancelled]
```

#### 状态详解

- **pending** - 准备开始，所有依赖已满足
- **in-progress** - 正在进行中
- **done** - 已完成并验证
- **blocked** - 被其他因素阻塞
- **deferred** - 暂时延期
- **cancelled** - 已取消，不再需要

### 📊 项目进度追踪

#### 查看项目整体进度

```bash
# 查看项目概览
task-master list --status=all
```

#### 生成进度报告

```bash
# 生成复杂度报告
task-master complexity-report
```

报告内容包括：
- 任务完成统计
- 剩余工作量估算
- 风险任务识别
- 资源分配建议

---

## 常用命令详解

<function_calls>
<invoke name="TodoWrite">
<parameter name="todos">[{"id": "1", "content": "\u521b\u5efa\u5c0f\u767d\u4f7f\u7528\u6307\u5357\u7684\u5927\u7eb2\u548c\u7ed3\u6784", "status": "completed"}, {"id": "2", "content": "\u7f16\u5199\u5b89\u88c5\u548c\u73af\u5883\u51c6\u5907\u90e8\u5206", "status": "completed"}, {"id": "3", "content": "\u7f16\u5199\u57fa\u7840\u6982\u5ff5\u548c\u672f\u8bed\u89e3\u91ca", "status": "completed"}, {"id": "4", "content": "\u7f16\u5199\u5feb\u901f\u4e0a\u624b\u6559\u7a0b\uff08\u7b2c\u4e00\u4e2a\u9879\u76ee\uff09", "status": "in_progress"}, {"id": "5", "content": "\u7f16\u5199\u5e38\u7528\u547d\u4ee4\u8be6\u89e3", "status": "pending"}, {"id": "6", "content": "\u7f16\u5199\u8fdb\u9636\u4f7f\u7528\u6280\u5de7", "status": "pending"}, {"id": "7", "content": "\u7f16\u5199\u5e38\u89c1\u95ee\u9898\u548c\u6545\u969c\u6392\u9664", "status": "pending"}, {"id": "8", "content": "\u6dfb\u52a0\u5b9e\u9645\u4f7f\u7528\u793a\u4f8b\u548c\u6700\u4f73\u5b9e\u8df5", "status": "pending"}]