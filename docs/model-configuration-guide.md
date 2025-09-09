# Task Master AI 模型配置指南

本文档详细介绍了 Task Master 项目中AI模型配置的各种方法，包括命令行操作、配置文件管理和最佳实践。

## 配置概览

Task Master 支持三种类型的AI模型配置：

- **主模型 (Main Model)**: 用于主要任务生成和更新
- **研究模型 (Research Model)**: 用于增强研究模式的操作
- **备用模型 (Fallback Model)**: 当主模型失败时使用的备份模型

## 配置流程图

```mermaid
flowchart TD
    A[开始配置] --> B{是否已有配置?}
    B -->|是| C[查看当前配置]
    B -->|否| D[初始化项目]
    
    D --> E[交互式模型设置]
    C --> F{需要修改配置?}
    F -->|是| G[选择配置方法]
    F -->|否| H[配置完成]
    
    E --> I[选择提供商]
    I --> J[配置API密钥]
    J --> K[测试连接]
    K --> L{连接成功?}
    L -->|是| M[保存配置]
    L -->|否| N[重新配置]
    
    G --> O[命令行设置]
    G --> P[直接编辑文件]
    G --> Q[交互式设置]
    
    O --> R[设置特定模型]
    P --> S[编辑配置文件]
    Q --> I
    
    N --> I
    M --> H
    R --> H
    S --> H
```

## 1. 命令行配置方法

### 1.1 查看当前配置

```bash
# 显示当前模型配置状态
task-master models
```

输出示例：
```
Task Master AI Model Configuration
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Main:     ✅ claude-3-7-sonnet-20250219 (configured)
Research: ✅ sonar-pro (configured)  
Fallback: ⚠️  Not configured (optional)

Available Models:
- claude-sonnet-4-20250514
- claude-3-7-sonnet-20250219
- gpt-4o
- perplexity-sonar-pro
```

### 1.2 交互式模型设置

最推荐的配置方法，提供引导式设置：

```bash
# 运行交互式配置
task-master models --setup
```

**设置过程：**

1. **环境检查**
   - 检测现有API密钥
   - 显示当前配置
   - 识别缺失的提供商

2. **提供商选择**
   - 选择主要提供商（必需）
   - 选择研究提供商（推荐）
   - 配置备用提供商（可选）

3. **API密钥配置**
   - 提示输入缺失的密钥
   - 验证密钥格式
   - 测试连接性
   - 保存配置

### 1.3 单独设置模型

```bash
# 设置主模型
task-master models --set-main claude-sonnet-4-20250514

# 设置研究模型
task-master models --set-research sonar-pro

# 设置备用模型
task-master models --set-fallback claude-3-7-sonnet-20250219
```

### 1.4 特定提供商配置

```bash
# 使用 OpenRouter 自定义模型
task-master models --set-main "openai/gpt-4o" --openrouter

# 使用 Ollama 本地模型
task-master models --set-main "llama3.3:latest" --ollama

# 使用 Azure OpenAI
task-master models --set-main "gpt-4o" --azure

# 使用 Bedrock 模型
task-master models --set-main "us.anthropic.claude-sonnet-4-20250514-v1:0" --bedrock

# 使用 Claude Code
task-master models --set-main "sonnet" --claude-code

# 使用 Gemini CLI
task-master models --set-main "gemini-2.5-pro" --gemini-cli
```

## 2. 配置文件管理

### 2.1 配置文件结构

主配置文件位于：`.taskmaster/config.json`

```json
{
  "models": {
    "main": {
      "provider": "anthropic",
      "modelId": "claude-3-7-sonnet-20250219",
      "maxTokens": 100000,
      "temperature": 0.2
    },
    "research": {
      "provider": "perplexity",
      "modelId": "sonar-pro",
      "maxTokens": 8700,
      "temperature": 0.1
    },
    "fallback": {
      "provider": "anthropic",
      "modelId": "claude-3-7-sonnet-20250219",
      "maxTokens": 8192,
      "temperature": 0.2
    }
  },
  "global": {
    "logLevel": "info",
    "debug": false,
    "defaultSubtasks": 5,
    "defaultPriority": "medium",
    "projectName": "Taskmaster",
    "defaultTag": "master",
    "responseLanguage": "English"
  }
}
```

### 2.2 API密钥配置

API密钥存储在 `.env` 文件中：

```env
# 必需的API密钥
ANTHROPIC_API_KEY="sk-ant-api03-..."          # Claude模型
PERPLEXITY_API_KEY="pplx-..."                 # Perplexity研究模型

# 可选的API密钥
OPENAI_API_KEY="sk-proj-..."                  # OpenAI GPT模型
GOOGLE_API_KEY="AIza..."                      # Google Gemini模型
MISTRAL_API_KEY="..."                         # Mistral AI模型
XAI_API_KEY="..."                            # xAI Grok模型
GROQ_API_KEY="..."                           # Groq模型
OPENROUTER_API_KEY="..."                     # OpenRouter平台
AZURE_OPENAI_API_KEY="..."                  # Azure OpenAI
OLLAMA_API_KEY="..."                         # Ollama远程服务器
GITHUB_API_KEY="ghp_..."                     # GitHub功能
```

## 3. 支持的AI提供商

### 3.1 提供商架构图

```mermaid
graph TB
    TM[Task Master] --> MC[模型配置]
    
    MC --> MM[主模型]
    MC --> RM[研究模型] 
    MC --> FM[备用模型]
    
    MM --> A[Anthropic Claude]
    MM --> O[OpenAI GPT]
    MM --> G[Google Gemini]
    MM --> X[xAI Grok]
    MM --> GR[Groq]
    MM --> P[Perplexity]
    MM --> OR[OpenRouter]
    MM --> OL[Ollama]
    MM --> AZ[Azure OpenAI]
    MM --> BR[AWS Bedrock]
    MM --> CC[Claude Code]
    MM --> GC[Gemini CLI]
    MM --> MCP[MCP Sampling]
    
    A --> A1[claude-sonnet-4-20250514]
    A --> A2[claude-opus-4-20250514] 
    A --> A3[claude-3-7-sonnet-20250219]
    
    O --> O1[gpt-4o]
    O --> O2[o1]
    O --> O3[o3]
    O --> O4[gpt-5]
    
    G --> G1[gemini-2.5-pro-preview]
    G --> G2[gemini-2.0-flash]
    
    X --> X1[grok-3]
    X --> X2[grok-4]
    
    P --> P1[sonar-pro]
    P --> P2[sonar-reasoning-pro]
```

### 3.2 模型性能对比

| 提供商 | 推荐模型 | SWE得分 | 输入成本 | 输出成本 | 适用场景 |
|--------|----------|---------|----------|----------|----------|
| Anthropic | claude-sonnet-4-20250514 | 0.727 | $3 | $15 | 主模型，代码生成 |
| Anthropic | claude-opus-4-20250514 | 0.725 | $15 | $75 | 复杂任务，高质量 |
| OpenAI | gpt-5 | 0.749 | $5 | $20 | 最新能力，实验性 |
| OpenAI | gpt-4o | 0.332 | $2.5 | $10 | 平衡性能成本 |
| Perplexity | sonar-pro | - | $3 | $15 | 研究任务 |
| Google | gemini-2.5-pro | 0.72 | 免费 | 免费 | 预览功能 |
| Claude Code | sonnet | 0.727 | 免费 | 免费 | 开发环境 |
| Gemini CLI | gemini-2.5-pro | 0.72 | 免费 | 免费 | CLI集成 |

## 4. 配置最佳实践

### 4.1 推荐配置组合

#### 最佳结果配置
```json
{
  "main": "claude-sonnet-4-20250514",      // 高质量代码生成
  "research": "perplexity/sonar-pro",      // 优秀的研究能力
  "fallback": "claude-3-7-sonnet-20250219" // 可靠备用
}
```

#### 预算友好配置
```json
{
  "main": "openai/gpt-4o-mini",           // 低成本主力
  "research": "perplexity/sonar",         // 基础研究
  "fallback": "gemini-cli/gemini-2.5-flash" // 免费备用
}
```

#### 最大能力配置
```json
{
  "main": "openai/gpt-5",                 // 最新能力
  "research": "perplexity/sonar-pro",     // 深度研究
  "fallback": "claude-opus-4-20250514"   // 最强备用
}
```

#### 免费配置
```json
{
  "main": "claude-code/sonnet",           // Claude Code免费
  "research": "gemini-cli/gemini-2.5-pro", // Gemini CLI免费
  "fallback": "ollama/llama3.3:latest"   // 本地模型
}
```

### 4.2 配置决策流程

```mermaid
flowchart TD
    S[开始选择配置] --> Q1{预算考虑?}
    Q1 -->|高预算| HP[高性能配置]
    Q1 -->|中等预算| MP[平衡配置]
    Q1 -->|低预算/免费| FP[免费配置]
    
    HP --> HPM[Claude Sonnet-4 + Perplexity Pro]
    MP --> MPM[GPT-4o + Perplexity Basic]
    FP --> FPM[Claude Code + Gemini CLI]
    
    HPM --> Q2{需要研究功能?}
    MPM --> Q2
    FPM --> Q2
    
    Q2 -->|是| RS[启用研究模型]
    Q2 -->|否| NRS[仅主模型]
    
    RS --> Q3{需要容错性?}
    NRS --> Q3
    
    Q3 -->|是| FB[配置备用模型]
    Q3 -->|否| NFB[无备用模型]
    
    FB --> END[配置完成]
    NFB --> END
```

## 5. 环境特定配置

### 5.1 开发环境

```bash
# 本地开发 - 使用免费或低成本模型
export ANTHROPIC_API_KEY="your_dev_key"
task-master models --set-main claude-code/sonnet --claude-code
task-master models --set-research gemini-cli/gemini-2.5-flash --gemini-cli
```

### 5.2 生产环境

```bash
# 生产环境 - 使用高性能模型
export ANTHROPIC_API_KEY="your_prod_key" 
export PERPLEXITY_API_KEY="your_perplexity_key"
task-master models --set-main claude-sonnet-4-20250514
task-master models --set-research sonar-pro
task-master models --set-fallback claude-3-7-sonnet-20250219
```

### 5.3 团队协作配置

```bash
# 团队共享配置文件
# .taskmaster/config.json 存储模型选择
# .env.example 提供API密钥模板
# 每个开发者配置自己的 .env 文件
```

## 6. 故障排除

### 6.1 常见问题诊断

```mermaid
flowchart TD
    P[配置问题] --> T1{API密钥问题?}
    T1 -->|是| K[检查密钥格式和有效性]
    T1 -->|否| T2{模型不可用?}
    
    K --> K1[验证API密钥格式]
    K1 --> K2[测试API连接]
    K2 --> K3[检查配额限制]
    
    T2 -->|是| M[选择替代模型]
    T2 -->|否| T3{配置文件错误?}
    
    M --> M1[查看可用模型列表]
    M1 --> M2[选择兼容模型]
    
    T3 -->|是| C[修复配置文件]
    T3 -->|否| O[其他问题]
    
    C --> C1[验证JSON格式]
    C1 --> C2[检查模型ID正确性]
    C2 --> C3[重新运行配置]
    
    O --> O1[查看日志]
    O1 --> O2[联系支持]
```

### 6.2 错误代码对照

| 错误类型 | 解决方案 |
|----------|----------|
| API密钥无效 | 检查密钥格式，确认有效期 |
| 模型不存在 | 使用 `task-master models` 查看可用模型 |
| 配额超限 | 升级API计划或使用备用模型 |
| 网络连接失败 | 检查网络设置和代理配置 |
| 配置文件损坏 | 重新运行 `--setup` 或手动修复JSON |

## 7. 高级配置选项

### 7.1 自定义模型参数

```json
{
  "models": {
    "main": {
      "provider": "anthropic",
      "modelId": "claude-sonnet-4-20250514",
      "maxTokens": 100000,      // 最大输出token
      "temperature": 0.2,       // 创意度 (0-1)
      "topP": 0.9,             // 采样参数
      "presencePenalty": 0.0,  // 存在惩罚
      "frequencyPenalty": 0.0  // 频率惩罚
    }
  }
}
```

### 7.2 提供商特定设置

```json
{
  "global": {
    "ollamaBaseURL": "http://localhost:11434/api",
    "azureOpenaiBaseURL": "https://your-endpoint.openai.azure.com/",
    "bedrockBaseURL": "https://bedrock.us-east-1.amazonaws.com",
    "timeoutMs": 30000,
    "retryAttempts": 3
  }
}
```

## 8. 总结

Task Master 提供了灵活而强大的AI模型配置系统，支持：

- **多种配置方式**: 命令行、交互式、文件编辑
- **丰富的提供商支持**: 13个主要AI提供商
- **角色化模型配置**: 主模型、研究模型、备用模型
- **环境适配**: 开发、测试、生产环境配置
- **成本优化**: 从免费到高端的配置选项

通过合理配置AI模型，可以在成本、性能和功能之间找到最佳平衡，为项目提供强大的AI支持能力。

---

*此文档随Task Master版本更新，请定期检查最新版本。*