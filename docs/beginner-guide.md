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

### 📁 项目管理命令

#### `task-master init` - 初始化新项目
```bash
# 基础初始化
task-master init

# 使用默认配置快速初始化
task-master init --yes

# 指定项目信息
task-master init --name="我的项目" --description="项目描述" --author="你的名字"

# 选择特定编辑器规则
task-master init --rules cursor,vscode,windsurf
```

**参数说明：**
- `--yes` - 跳过所有提示，使用默认值
- `--name` - 项目名称
- `--description` - 项目描述
- `--author` - 作者信息
- `--rules` - 选择编辑器规则（cursor, vscode, windsurf等）

#### `task-master models` - 配置AI模型
```bash
# 交互式配置（推荐新手）
task-master models --setup

# 查看当前配置
task-master models

# 设置特定模型
task-master models --set-main claude-3-5-sonnet-20241022
task-master models --set-research perplexity-llama-3.1-sonar-large-128k-online
task-master models --set-fallback gpt-4o-mini
```

### 📋 任务管理命令

#### `task-master list` - 查看任务列表
```bash
# 基础列表
task-master list

# 显示子任务
task-master list --with-subtasks

# 按状态过滤
task-master list --status=pending
task-master list --status=in-progress
task-master list --status=done

# 显示特定标签的任务
task-master list --tag=feature-auth
```

#### `task-master show` - 查看任务详情
```bash
# 查看单个任务
task-master show 1

# 查看多个任务
task-master show 1,2,3

# 查看子任务
task-master show 1.1,1.2

# 混合查看父任务和子任务
task-master show 1,1.1,2,2.3
```

#### `task-master next` - 获取下一个任务
```bash
# 获取建议的下一个任务
task-master next

# 考虑特定标签
task-master next --tag=backend
```

### ✅ 任务状态管理

#### `task-master set-status` - 更改任务状态
```bash
# 标记任务为进行中
task-master set-status --id=1.1 --status=in-progress

# 标记任务完成
task-master set-status --id=1.1 --status=done

# 标记任务被阻塞
task-master set-status --id=1.1 --status=blocked

# 标记任务延期
task-master set-status --id=1.1 --status=deferred

# 取消任务
task-master set-status --id=1.1 --status=cancelled
```

### 🤖 AI增强命令

#### `task-master parse-prd` - 解析PRD文档
```bash
# 基础解析
task-master parse-prd .taskmaster/docs/prd.txt

# 限制生成的任务数量
task-master parse-prd .taskmaster/docs/prd.txt --num-tasks=5

# 让AI决定任务数量
task-master parse-prd .taskmaster/docs/prd.txt --num-tasks=0

# 追加模式（添加到现有任务）
task-master parse-prd new-features.txt --append
```

#### `task-master add-task` - 添加新任务
```bash
# 基础添加
task-master add-task --prompt="实现用户登录功能"

# 使用研究模式（获取最新最佳实践）
task-master add-task --prompt="实现React Native推送通知" --research

# 指定优先级
task-master add-task --prompt="修复关键安全漏洞" --priority=high
```

#### `task-master expand` - 扩展任务
```bash
# 扩展特定任务为子任务
task-master expand --id=2

# 使用研究模式扩展
task-master expand --id=2 --research

# 强制重新扩展已有子任务的任务
task-master expand --id=2 --force

# 扩展所有符合条件的任务
task-master expand --all --research
```

#### `task-master update-task` - 更新任务
```bash
# 更新任务信息
task-master update-task --id=2 --prompt="需要考虑移动端适配"

# 使用研究模式更新
task-master update-task --id=2 --prompt="集成最新的React 19特性" --research
```

#### `task-master update-subtask` - 更新子任务
```bash
# 添加实施笔记
task-master update-subtask --id=2.1 --prompt="已完成API设计，使用了RESTful架构，响应时间控制在200ms以内"

# 添加问题记录
task-master update-subtask --id=2.1 --prompt="遇到CORS问题，已通过配置nginx解决"

# 添加优化建议
task-master update-subtask --id=2.1 --prompt="建议后续考虑引入Redis缓存提升性能"
```

### 📊 分析和报告

#### `task-master analyze-complexity` - 分析复杂度
```bash
# 分析所有任务复杂度
task-master analyze-complexity --research

# 分析特定范围的任务
task-master analyze-complexity --from=1 --to=5
```

#### `task-master complexity-report` - 生成复杂度报告
```bash
# 查看复杂度分析报告
task-master complexity-report
```

#### `task-master research` - 独立研究功能
```bash
# 研究特定技术话题
task-master research "React 19 Server Components最佳实践"

# 结合项目上下文研究
task-master research "如何优化大型React应用的性能" --context
```

### 🔧 工具和维护命令

#### `task-master generate` - 生成任务文件
```bash
# 重新生成所有任务markdown文件
task-master generate

# 这个命令通常自动执行，但在数据不同步时很有用
```

#### `task-master validate-dependencies` - 验证依赖关系
```bash
# 检查任务依赖是否有问题
task-master validate-dependencies

# 修复依赖问题
task-master fix-dependencies
```

### 🏷️ 标签管理命令

#### 标签系统基础操作
```bash
# 查看所有标签
task-master list-tags

# 创建新标签
task-master add-tag --name=feature-payment --description="支付功能开发"

# 切换当前工作标签
task-master use-tag --name=feature-payment

# 复制标签中的任务
task-master copy-tag --from=master --to=feature-payment

# 重命名标签
task-master rename-tag --from=old-name --to=new-name

# 删除标签
task-master delete-tag --name=obsolete-feature
```

#### 跨标签任务移动
```bash
# 移动任务到其他标签
task-master move --from=1 --from-tag=master --to-tag=feature-auth

# 批量移动任务
task-master move --from=1,2,3 --from-tag=backlog --to-tag=in-progress

# 包含依赖任务一起移动
task-master move --from=1 --from-tag=master --to-tag=feature-auth --with-dependencies
```

### 📈 命令组合使用技巧

#### 快速开发工作流
```bash
# 1. 查看下一个任务
task-master next

# 2. 开始任务
task-master set-status --id=1.1 --status=in-progress

# 3. 在开发过程中添加笔记
task-master update-subtask --id=1.1 --prompt="正在实现登录验证逻辑"

# 4. 完成任务
task-master set-status --id=1.1 --status=done

# 5. 查看下一个任务
task-master next
```

#### 项目规划工作流
```bash
# 1. 分析项目复杂度
task-master analyze-complexity --research

# 2. 批量扩展高复杂度任务
task-master expand --all --research

# 3. 查看完整项目结构
task-master list --with-subtasks

# 4. 生成项目报告
task-master complexity-report
```

---

## 进阶使用技巧

### 🎯 最佳实践

#### 1. **PRD编写技巧**

**✅ 好的PRD示例：**
```text
# 电商平台用户系统 PRD

## 功能概述
实现一个完整的用户管理系统，支持注册、登录、个人资料管理等功能。

## 详细需求

### 用户注册
- 支持邮箱+密码注册
- 支持手机号+验证码注册
- 支持第三方登录（微信、微博、GitHub）
- 注册时需要邮箱/手机验证
- 密码强度检查（至少8位，包含数字和字母）

### 用户登录
- 支持邮箱/用户名/手机号登录
- 支持记住登录状态（7天）
- 登录失败5次后锁定账户30分钟
- 支持找回密码功能

## 技术要求
- 后端使用Node.js + Express
- 数据库使用PostgreSQL
- 前端使用React + TypeScript
- 使用JWT进行身份认证
- 密码使用bcrypt加密存储
```

**❌ 不好的PRD示例：**
```text
做一个用户系统，要能注册登录。
```

#### 2. **任务粒度控制**

**合适的任务粒度：**
- ✅ "实现用户登录API接口"（2-4小时）
- ✅ "设计用户注册表单UI"（1-2小时）
- ✅ "编写用户注册功能的单元测试"（1-3小时）

**不合适的任务粒度：**
- ❌ "实现用户系统"（太大，几天到几周）
- ❌ "修改按钮颜色"（太小，几分钟）

#### 3. **依赖关系管理**

```bash
# 查看任务依赖关系
task-master show 1 --dependencies

# 添加依赖关系
task-master add-dependency --id=1.2 --depends-on=1.1

# 移除依赖关系
task-master remove-dependency --id=1.2 --depends-on=1.1
```

#### 4. **有效使用研究模式**

**何时使用 `--research` 标志：**
- ✅ 涉及新技术或不熟悉的领域
- ✅ 需要了解最新最佳实践
- ✅ 安全相关的实现
- ✅ 性能优化任务

**示例：**
```bash
# 研究最新的React性能优化技巧
task-master add-task --prompt="优化大列表渲染性能" --research

# 研究安全最佳实践
task-master add-task --prompt="实现安全的密码重置功能" --research
```

### 🔄 工作流模式

#### 1. **瀑布模式** - 适合需求明确的项目
```bash
# 一次性解析完整PRD
task-master parse-prd complete-spec.txt

# 分析所有任务复杂度
task-master analyze-complexity --research

# 扩展所有主要任务
task-master expand --all --research

# 按顺序执行任务
task-master next
```

#### 2. **敏捷模式** - 适合需求变化的项目
```bash
# 先解析MVP功能
task-master parse-prd mvp-spec.txt --num-tasks=5

# 完成第一批任务后追加新功能
task-master parse-prd additional-features.txt --append

# 根据反馈调整任务
task-master update-task --id=2 --prompt="根据用户反馈，需要简化注册流程"
```

#### 3. **研究驱动模式** - 适合技术探索项目
```bash
# 大量使用研究功能
task-master add-task --prompt="评估不同的状态管理方案" --research
task-master add-task --prompt="调研最新的部署方案" --research

# 基于研究结果更新任务
task-master update --from=1 --prompt="基于调研结果，决定使用Zustand作为状态管理" --research
```

### 🏷️ 高级标签使用

#### 多环境管理
```bash
# 开发环境任务
task-master use-tag --name=development
task-master add-task --prompt="配置开发环境热重载"

# 测试环境任务
task-master use-tag --name=testing
task-master add-task --prompt="配置自动化测试流水线"

# 生产环境任务
task-master use-tag --name=production
task-master add-task --prompt="配置生产环境监控"
```

#### 功能分支管理
```bash
# 为每个功能创建独立标签
task-master add-tag --name=feature-payment --description="支付功能开发"
task-master add-tag --name=feature-notification --description="通知系统"

# 在功能完成后合并任务
task-master copy-tag --from=feature-payment --to=master
```

### 📊 进度追踪和报告

#### 生成项目报告
```bash
# 获取详细的复杂度报告
task-master complexity-report > project-report.txt

# 查看特定时间段的任务完成情况
task-master list --status=done --with-subtasks
```

#### 团队协作技巧
```bash
# 为团队成员分配不同标签
task-master add-tag --name=backend-team
task-master add-tag --name=frontend-team

# 移动任务到对应团队
task-master move --from=1,2,3 --to-tag=backend-team
task-master move --from=4,5,6 --to-tag=frontend-team
```

---

## 与AI编辑器集成

Task Master AI 与主流AI编辑器深度集成，提供无缝的开发体验。

### 🎨 Cursor 集成

#### MCP配置
创建或编辑 `.cursor/mcp.json` 文件：

```json
{
  "mcpServers": {
    "task-master-ai": {
      "command": "npx",
      "args": ["-y", "--package=task-master-ai", "task-master-ai"],
      "env": {
        "ANTHROPIC_API_KEY": "你的Claude密钥",
        "PERPLEXITY_API_KEY": "你的Perplexity密钥",
        "OPENAI_API_KEY": "你的OpenAI密钥"
      }
    }
  }
}
```

#### 在Cursor中使用
```text
# 在Cursor AI聊天中直接使用

"初始化taskmaster项目"
"解析我的PRD文档"
"显示下一个要做的任务"
"将任务1.1标记为完成"
"扩展任务2，包含详细的实施步骤"
```

### 💫 Claude Code 集成

Task Master 对 Claude Code 有特殊优化：

```bash
# 配置Claude Code模型（无需API密钥）
task-master models --set-main claude-code/sonnet
task-master models --set-research claude-code/opus
```

#### .mcp.json 配置
```json
{
  "mcpServers": {
    "task-master-ai": {
      "command": "npx",
      "args": ["-y", "--package=task-master-ai", "task-master-ai"],
      "env": {}
    }
  }
}
```

### 🌀 VS Code 集成

#### MCP配置
创建 `.vscode/mcp.json`：

```json
{
  "servers": {
    "task-master-ai": {
      "command": "npx",
      "args": ["-y", "--package=task-master-ai", "task-master-ai"],
      "type": "stdio",
      "env": {
        "ANTHROPIC_API_KEY": "你的密钥"
      }
    }
  }
}
```

### 🔧 自定义工作流

#### 创建快捷命令
在编辑器中创建自定义命令文件：

**`.claude/commands/next-task.md`:**
```markdown
获取并显示下一个Task Master任务

步骤：
1. 运行 `task-master next` 获取建议的下一个任务
2. 显示任务的详细信息
3. 询问用户是否开始这个任务
4. 如果确认，将任务标记为 `in-progress`
```

**`.cursor/rules/taskmaster.mdc`:**
```markdown
---
description: Task Master工作流规则
alwaysApply: true
---

- 开始新任务前，始终运行 `task-master next` 获取建议
- 完成任务时，使用 `task-master set-status --id=X --status=done` 标记
- 在实施过程中，使用 `task-master update-subtask` 记录重要笔记
- 遇到阻塞问题时，使用 `task-master set-status --id=X --status=blocked`
```

---

## 实际项目案例

### 🎯 案例1：个人博客网站

**项目背景：** 创建一个基于React的个人技术博客

**PRD示例：**
```text
# 个人技术博客 PRD

## 项目目标
创建一个现代化的个人技术博客，支持Markdown文章发布、标签分类、搜索功能。

## 核心功能
### 文章管理
- 支持Markdown格式文章
- 文章分类和标签系统
- 文章搜索功能
- 代码语法高亮

### 用户体验
- 响应式设计
- 深色/浅色主题切换
- 评论系统集成
- RSS订阅支持

### 技术栈
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- MDX for content
- Prisma + PostgreSQL
```

**执行流程：**
```bash
# 1. 项目初始化
mkdir tech-blog
cd tech-blog
task-master init --name="技术博客" --author="你的名字"

# 2. 解析PRD
task-master parse-prd .taskmaster/docs/prd.txt

# 3. 分析复杂度
task-master analyze-complexity --research

# 4. 查看生成的任务结构
task-master list --with-subtasks
```

**预期任务结构：**
```
🎯 任务 1: 项目基础架构
   📝 1.1 初始化Next.js项目
   📝 1.2 配置TypeScript和ESLint
   📝 1.3 集成Tailwind CSS
   📝 1.4 配置Prisma数据库

🎯 任务 2: 内容管理系统
   📝 2.1 设计文章数据模型
   📝 2.2 实现MDX内容解析
   📝 2.3 创建文章CRUD接口
   📝 2.4 实现标签分类系统

🎯 任务 3: 前端界面开发
   📝 3.1 设计整体布局组件
   📝 3.2 实现文章列表页面
   📝 3.3 实现文章详情页面
   📝 3.4 添加搜索功能界面
```

### 🛒 案例2：电商微服务系统

**项目背景：** 构建一个可扩展的电商后端系统

**复杂项目的标签策略：**
```bash
# 按服务划分标签
task-master add-tag --name=user-service --description="用户服务"
task-master add-tag --name=product-service --description="商品服务"  
task-master add-tag --name=order-service --description="订单服务"
task-master add-tag --name=payment-service --description="支付服务"
task-master add-tag --name=infrastructure --description="基础设施"

# 为每个服务分别解析PRD
task-master use-tag --name=user-service
task-master parse-prd user-service-prd.txt

task-master use-tag --name=product-service
task-master parse-prd product-service-prd.txt
```

**跨服务依赖管理：**
```bash
# 查看服务间依赖关系
task-master show 1 --dependencies

# 设置跨标签依赖
task-master add-dependency --id=order-1.1 --depends-on=user-1.2 --cross-tag
```

### 📱 案例3：React Native移动应用

**项目特点：** 需要考虑iOS和Android双平台

**平台分离策略：**
```bash
# 创建平台特定标签
task-master add-tag --name=common --description="通用功能"
task-master add-tag --name=ios --description="iOS特定功能"
task-master add-tag --name=android --description="Android特定功能"

# 通用功能开发
task-master use-tag --name=common
task-master add-task --prompt="实现用户认证逻辑" --research

# 平台特定功能
task-master use-tag --name=ios
task-master add-task --prompt="集成iOS推送通知" --research

task-master use-tag --name=android
task-master add-task --prompt="实现Android生物识别认证" --research
```

**研究驱动的开发：**
```bash
# 技术调研任务
task-master add-task --prompt="调研React Navigation 7的新特性和迁移方案" --research
task-master add-task --prompt="评估Expo SDK 50的新功能" --research
task-master add-task --prompt="比较不同的状态管理方案性能" --research
```

---

## 常见问题解答

### ❓ 基础使用问题

**Q: 我是编程新手，Task Master适合我吗？**
A: 非常适合！Task Master的核心优势就是将复杂的项目分解成简单的步骤。你只需要用自然语言描述想做什么，AI会帮你规划具体的实施路径。

**Q: 我需要学习特定的语法或格式吗？**
A: 不需要。PRD文档用普通的中文或英文编写即可，就像写给朋友的说明一样自然。

**Q: 可以用于非编程项目吗？**
A: 虽然Task Master专为开发项目优化，但也可以用于其他需要项目管理的场景，如产品设计、内容创作等。

### 🔑 API和配置问题

**Q: 我必须付费使用AI服务吗？**
A: 大部分AI服务都有免费额度。对于个人项目，通常免费额度就足够了。Claude Code集成甚至不需要API密钥。

**Q: 如何获得更多免费额度？**
A: 建议策略：
- 使用Claude Code（完全免费）
- 申请多个AI服务的免费账户
- 优先使用免费额度较多的服务（如Google Gemini）

**Q: API密钥安全吗？**
A: Task Master将API密钥存储在本地`.env`文件中，不会上传到任何服务器。确保将`.env`添加到`.gitignore`中。

### 📊 任务管理问题

**Q: 生成的任务太多/太少怎么办？**
A: 可以通过以下方式调整：
```bash
# 限制生成数量
task-master parse-prd prd.txt --num-tasks=5

# 让AI自动决定
task-master parse-prd prd.txt --num-tasks=0

# 后续手动添加
task-master add-task --prompt="需要补充的功能"
```

**Q: 如何处理任务优先级？**
A: Task Master会自动分析依赖关系和重要性。你也可以：
```bash
# 查看建议的下一个任务
task-master next

# 手动设置优先级（在更新任务时说明）
task-master update-task --id=1 --prompt="这是关键功能，需要优先完成"
```

**Q: 任务太复杂，无法完成怎么办？**
A: 可以进一步分解：
```bash
# 扩展任务为更细的子任务
task-master expand --id=1.1 --research

# 或者更新任务，让AI提供更详细的指导
task-master update-task --id=1.1 --prompt="请提供更详细的实施步骤"
```

### 🔧 技术集成问题

**Q: 在编辑器中看不到Task Master工具怎么办？**
A: 检查以下几点：
1. MCP配置文件路径是否正确
2. API密钥是否正确设置
3. 编辑器是否支持MCP（Cursor需要手动启用）
4. 尝试重启编辑器

**Q: 命令执行很慢怎么办？**
A: AI调用确实需要时间，特别是：
- 使用`--research`标志的命令
- `parse-prd`命令
- `analyze-complexity`命令

这是正常的，通常需要30秒到2分钟。

**Q: 如何在团队中使用？**
A: 建议策略：
- 每个团队成员使用自己的API密钥
- 使用Git共享`.taskmaster`文件夹（除了config.json）
- 为不同团队成员创建不同的标签
- 定期同步任务状态

### 🐛 错误处理问题

**Q: 遇到"API配额用完"错误怎么办？**
A: 解决方案：
1. 等待配额重置（通常每月重置）
2. 切换到其他AI服务
3. 升级到付费计划
4. 使用Claude Code（无配额限制）

**Q: 任务文件丢失或损坏怎么办？**
A: 可以重新生成：
```bash
# 重新生成所有任务文件
task-master generate

# 从备份恢复（如果有Git历史）
git checkout HEAD~1 -- .taskmaster/tasks/
```

**Q: 遇到其他错误怎么办？**
A: 调试步骤：
1. 检查API密钥是否正确
2. 确认网络连接正常
3. 查看`.taskmaster`目录权限
4. 尝试重新初始化项目
5. 查看GitHub Issues寻求帮助

---

## 故障排除指南

### 🔍 诊断问题

#### 1. **环境检查清单**
```bash
# 检查Node.js版本（需要18+）
node --version

# 检查Task Master安装
task-master --version

# 检查项目初始化状态
ls -la .taskmaster/

# 检查配置文件
cat .taskmaster/config.json
```

#### 2. **API连接测试**
```bash
# 测试基础功能（不需要API）
task-master list

# 测试AI功能
task-master models

# 如果失败，检查API密钥
echo $ANTHROPIC_API_KEY
cat .env | grep API_KEY
```

### 🛠️ 常见错误及解决方案

#### 错误1：`Command not found: task-master`
**原因：** 未正确安装或PATH配置问题
**解决方案：**
```bash
# 重新全局安装
npm install -g task-master-ai

# 或使用npx
npx task-master-ai --version

# 检查npm全局目录
npm list -g --depth=0
```

#### 错误2：`No API key found`
**原因：** API密钥未配置或路径错误
**解决方案：**
```bash
# 检查.env文件位置（应在项目根目录）
ls -la .env

# 检查.env文件内容格式
cat .env

# 重新配置模型
task-master models --setup
```

#### 错误3：`Project not initialized`
**原因：** 在非Task Master项目目录中运行命令
**解决方案：**
```bash
# 确认当前目录有.taskmaster文件夹
ls -la | grep taskmaster

# 如果没有，重新初始化
task-master init

# 或切换到正确目录
cd /path/to/your/project
```

#### 错误4：`Rate limit exceeded`
**原因：** API调用频率过高或配额用完
**解决方案：**
```bash
# 等待一段时间后重试
sleep 60 && task-master list

# 切换到备用模型
task-master models --set-fallback gpt-4o-mini

# 或使用免费的Claude Code
task-master models --set-main claude-code/sonnet
```

#### 错误5：`JSON parse error in tasks.json`
**原因：** 任务文件损坏
**解决方案：**
```bash
# 备份现有文件
cp .taskmaster/tasks/tasks.json .taskmaster/tasks/tasks.json.backup

# 重新生成任务文件
task-master generate

# 如果还有问题，从Git历史恢复
git checkout HEAD~1 -- .taskmaster/tasks/tasks.json
```

### 📊 性能优化

#### 1. **减少API调用**
```bash
# 避免频繁使用--research标志
task-master add-task --prompt="简单任务"  # 不使用--research

# 批量操作而不是单个操作
task-master expand --all  # 而不是逐个expand
```

#### 2. **本地缓存优化**
```bash
# 清理缓存（如果存在性能问题）
rm -rf .taskmaster/.cache

# 重新生成任务文件
task-master generate
```

#### 3. **使用更快的AI模型**
```bash
# 设置更快的模型作为主模型
task-master models --set-main gpt-4o-mini

# 只在需要时使用研究模式
task-master models --set-research perplexity-llama-3.1-sonar-large-128k-online
```

### 📋 维护最佳实践

#### 定期维护任务
```bash
# 每周检查依赖关系
task-master validate-dependencies

# 每月重新生成任务文件
task-master generate

# 定期清理完成的任务（可选）
task-master list --status=done | grep "completed over 30 days ago"
```

#### 备份策略
```bash
# 将.taskmaster目录添加到Git
git add .taskmaster/
git commit -m "Update task management data"

# 定期导出任务数据
cp .taskmaster/tasks/tasks.json backup-$(date +%Y%m%d).json
```

#### 团队同步
```bash
# 同步前先拉取最新更改
git pull origin main

# 解决任务冲突（如果有）
task-master validate-dependencies
task-master fix-dependencies

# 推送更新
git push origin main
```

---

## 🎓 结语

恭喜你！通过这个详细指南，你已经掌握了Task Master AI的全部功能。现在你可以：

✅ **轻松管理任何规模的项目** - 从个人作品到复杂的企业应用
✅ **利用AI智能分解复杂任务** - 让开发变得更加高效和有序  
✅ **与现代开发工具无缝集成** - 在你熟悉的编辑器中直接使用
✅ **应用最佳实践和工作流** - 避免常见的项目管理陷阱

### 🚀 下一步建议

1. **立即开始你的第一个项目** - 实践是最好的学习方式
2. **加入社区** - 访问 [GitHub](https://github.com/eyaltoledano/claude-task-master) 获取最新信息
3. **分享你的经验** - 帮助其他开发者更好地使用这个工具
4. **持续改进** - 根据实际使用经验优化你的工作流

### 💡 记住这些关键点

- **从小项目开始** - 先熟悉基础功能再处理复杂项目
- **充分利用AI能力** - 不要害怕使用`--research`模式
- **保持任务粒度合适** - 每个任务2-4小时最为理想
- **及时记录和更新** - 好的笔记是项目成功的关键

Task Master AI 不仅是一个工具，更是你的智能开发伙伴。它会随着你的使用越来越了解你的习惯，提供越来越精准的建议。

**现在就开始你的第一个Task Master项目吧！** 🎉

---

*本指南持续更新中，如有问题或建议，欢迎提交到项目的GitHub页面。*

<function_calls>
<invoke name="TodoWrite">
<parameter name="todos">[{"id": "1", "content": "\u521b\u5efa\u5c0f\u767d\u4f7f\u7528\u6307\u5357\u7684\u5927\u7eb2\u548c\u7ed3\u6784", "status": "completed"}, {"id": "2", "content": "\u7f16\u5199\u5b89\u88c5\u548c\u73af\u5883\u51c6\u5907\u90e8\u5206", "status": "completed"}, {"id": "3", "content": "\u7f16\u5199\u57fa\u7840\u6982\u5ff5\u548c\u672f\u8bed\u89e3\u91ca", "status": "completed"}, {"id": "4", "content": "\u7f16\u5199\u5feb\u901f\u4e0a\u624b\u6559\u7a0b\uff08\u7b2c\u4e00\u4e2a\u9879\u76ee\uff09", "status": "in_progress"}, {"id": "5", "content": "\u7f16\u5199\u5e38\u7528\u547d\u4ee4\u8be6\u89e3", "status": "pending"}, {"id": "6", "content": "\u7f16\u5199\u8fdb\u9636\u4f7f\u7528\u6280\u5de7", "status": "pending"}, {"id": "7", "content": "\u7f16\u5199\u5e38\u89c1\u95ee\u9898\u548c\u6545\u969c\u6392\u9664", "status": "pending"}, {"id": "8", "content": "\u6dfb\u52a0\u5b9e\u9645\u4f7f\u7528\u793a\u4f8b\u548c\u6700\u4f73\u5b9e\u8df5", "status": "pending"}]