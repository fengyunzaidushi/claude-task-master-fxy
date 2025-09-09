# Gemini CLI 模型配置与自定义指南

本文档详细介绍 Task Master 中 Gemini CLI 提供商的源代码实现、配置方法和自定义选项。

## 目录

1. [源代码分析](#源代码分析)
2. [配置架构](#配置架构)
3. [自定义配置方法](#自定义配置方法)
4. [高级配置选项](#高级配置选项)
5. [源码深入解析](#源码深入解析)
6. [扩展开发指南](#扩展开发指南)

## 源代码分析

### 核心文件结构

```mermaid
graph TB
    A[gemini-cli.js] --> B[BaseAIProvider]
    A --> C[ai-sdk-provider-gemini-cli]
    A --> D[JSON处理模块]
    
    E[commands.js] --> F[--gemini-cli 参数处理]
    E --> G[模型设置逻辑]
    
    H[models.js] --> I[Gemini CLI 验证]
    H --> J[提供商映射]
    
    K[supported-models.json] --> L[gemini-2.5-pro]
    K --> M[gemini-2.5-flash]
    
    N[providers.js] --> O[CUSTOM_PROVIDERS.GEMINI_CLI]
    N --> P[提供商常量定义]
```

### 主要源代码文件

#### 1. `src/ai-providers/gemini-cli.js` - 核心提供商实现

```javascript
// 文件位置: D:\github\...\src\ai-providers\gemini-cli.js

export class GeminiCliProvider extends BaseAIProvider {
  constructor() {
    super();
    this.name = 'Gemini CLI';
  }

  // 认证验证 - 支持OAuth和API密钥
  validateAuth(params) {
    // Gemini CLI 主要使用OAuth认证
    // 也支持API密钥兼容模式
  }

  // 客户端获取
  async getClient(params) {
    await loadGeminiCliModule();
    
    let authOptions = {};
    if (params.apiKey && params.apiKey !== 'gemini-cli-no-key-required') {
      // API密钥模式
      authOptions = {
        authType: 'api-key',
        apiKey: params.apiKey
      };
    } else {
      // OAuth模式（推荐）
      authOptions = {
        authType: 'oauth-personal'
      };
    }
    
    return createGeminiProvider(authOptions);
  }
}
```

#### 2. `scripts/modules/commands.js` - CLI命令处理

```javascript
// --gemini-cli 参数定义
.option(
  '--gemini-cli',
  'Allow setting a Gemini CLI model ID (use with --set-*)'
)

// 使用示例
// task-master models --set-main gemini-2.5-pro --gemini-cli
```

#### 3. `scripts/modules/supported-models.json` - 支持的模型

```json
{
  "gemini-cli": [
    {
      "id": "gemini-2.5-pro",
      "swe_score": 0.72,
      "cost_per_1m_tokens": { "input": 0, "output": 0 },
      "allowed_roles": ["main", "fallback", "research"],
      "max_tokens": 65536,
      "supported": true
    },
    {
      "id": "gemini-2.5-flash", 
      "swe_score": 0.71,
      "cost_per_1m_tokens": { "input": 0, "output": 0 },
      "allowed_roles": ["main", "fallback", "research"],
      "max_tokens": 65536,
      "supported": true
    }
  ]
}
```

#### 4. `src/constants/providers.js` - 提供商常量

```javascript
export const CUSTOM_PROVIDERS = {
  AZURE: 'azure',
  VERTEX: 'vertex', 
  BEDROCK: 'bedrock',
  OPENROUTER: 'openrouter',
  OLLAMA: 'ollama',
  CLAUDE_CODE: 'claude-code',
  MCP: 'mcp',
  GEMINI_CLI: 'gemini-cli'  // Gemini CLI 常量
};
```

## 配置架构

### 配置流程图

```mermaid
flowchart TD
    A[用户执行命令] --> B{使用 --gemini-cli 参数?}
    B -->|是| C[验证模型ID]
    B -->|否| D[常规模型设置]
    
    C --> E{模型在支持列表?}
    E -->|是| F[直接设置]
    E -->|否| G[警告但仍设置]
    
    F --> H[更新配置文件]
    G --> H
    
    H --> I[检查认证方式]
    I --> J{有API密钥?}
    J -->|是| K[使用API密钥模式]
    J -->|否| L[使用OAuth模式]
    
    K --> M[完成配置]
    L --> N{OAuth已配置?}
    N -->|是| M
    N -->|否| O[提示运行 gemini 命令认证]
```

### 认证架构

```mermaid
graph LR
    A[Task Master] --> B{认证方式}
    B -->|推荐| C[OAuth个人认证]
    B -->|兼容| D[API密钥]
    
    C --> E[gemini CLI登录]
    E --> F[Google OAuth流程]
    F --> G[本地凭据存储]
    
    D --> H[GEMINI_API_KEY环境变量]
    H --> I[直接API调用]
    
    G --> J[ai-sdk-provider-gemini-cli]
    I --> J
    J --> K[Gemini API]
```

## 自定义配置方法

### 1. 命令行配置

#### 基本设置
```bash
# 设置主模型
task-master models --set-main gemini-2.5-pro --gemini-cli

# 设置研究模型
task-master models --set-research gemini-2.5-flash --gemini-cli

# 设置备用模型
task-master models --set-fallback gemini-2.5-pro --gemini-cli
```

#### 交互式设置
```bash
# 运行交互式配置，选择 gemini-cli 作为提供商
task-master models --setup
```

### 2. 配置文件直接编辑

#### `.taskmaster/config.json` 示例
```json
{
  "models": {
    "main": {
      "provider": "gemini-cli",
      "modelId": "gemini-2.5-pro",
      "maxTokens": 65536,
      "temperature": 0.2
    },
    "research": {
      "provider": "gemini-cli", 
      "modelId": "gemini-2.5-pro",
      "maxTokens": 65536,
      "temperature": 0.1
    },
    "fallback": {
      "provider": "gemini-cli",
      "modelId": "gemini-2.5-flash",
      "maxTokens": 65536,
      "temperature": 0.2
    }
  },
  "global": {
    "logLevel": "info",
    "debug": false,
    "defaultSubtasks": 5,
    "defaultPriority": "medium",
    "projectName": "MyProject",
    "defaultTag": "master",
    "responseLanguage": "Chinese"
  }
}
```

### 3. 环境变量配置

#### OAuth模式（推荐）
```bash
# 无需设置API密钥，使用OAuth认证
# 首先运行gemini CLI进行认证
gemini
# 在CLI中选择 Login with Google
```

#### API密钥模式（兼容）
```bash
# 设置API密钥（如果需要）
export GEMINI_API_KEY="your-gemini-api-key"

# 或在.env文件中
echo "GEMINI_API_KEY=your-gemini-api-key" >> .env
```

## 高级配置选项

### 1. 自定义模型参数

#### 温度控制
```json
{
  "models": {
    "main": {
      "provider": "gemini-cli",
      "modelId": "gemini-2.5-pro",
      "temperature": 0.1,    // 更保守的输出
      "maxTokens": 32000     // 减少最大令牌
    }
  }
}
```

#### 角色特定配置
```json
{
  "models": {
    "main": {
      "provider": "gemini-cli",
      "modelId": "gemini-2.5-pro",
      "temperature": 0.2,
      "maxTokens": 65536
    },
    "research": {
      "provider": "gemini-cli", 
      "modelId": "gemini-2.5-pro",
      "temperature": 0.1,    // 研究更严格
      "maxTokens": 65536
    },
    "fallback": {
      "provider": "gemini-cli",
      "modelId": "gemini-2.5-flash",  // 使用更快的模型
      "temperature": 0.3,
      "maxTokens": 32000
    }
  }
}
```

### 2. 自定义认证配置

#### 高级OAuth选项
```javascript
// 在源码中扩展认证选项
authOptions = {
  authType: 'oauth-personal',
  scopes: ['https://www.googleapis.com/auth/generative-ai'],
  redirectUri: 'http://localhost:8080/callback'
};
```

#### 企业环境配置
```javascript
// 支持企业OAuth配置
authOptions = {
  authType: 'oauth-enterprise',
  domain: 'your-company.com',
  clientId: 'your-client-id'
};
```

### 3. 自定义基础URL

#### 配置私有端点
```json
{
  "global": {
    "geminiCliBaseURL": "https://your-private-gemini-endpoint.com/v1",
    "geminiCliTimeout": 60000,
    "geminiCliRetries": 3
  }
}
```

## 源码深入解析

### 1. 特殊的JSON处理逻辑

Gemini CLI提供商包含了复杂的JSON提取和处理逻辑：

#### JSON检测算法
```javascript
// 文件: src/ai-providers/gemini-cli.js:152-176

_detectJsonRequest(messages) {
  const userMessages = messages.filter((msg) => msg.role === 'user');
  const combinedText = userMessages
    .map((msg) => msg.content)
    .join(' ')
    .toLowerCase();

  // 检测JSON请求的指标
  const jsonIndicators = [
    'json', 'respond only with', 'return only', 'output only',
    'format:', 'structure:', 'schema:', '{"', '[{',
    'subtasks', 'array', 'object'
  ];

  return jsonIndicators.some((indicator) => combinedText.includes(indicator));
}
```

#### 智能JSON提取
```javascript
// 文件: src/ai-providers/gemini-cli.js:253-380

extractJson(text) {
  if (!text || typeof text !== 'string') {
    return text;
  }

  let content = text.trim();
  
  // 移除常见包装器
  content = content
    .replace(/^.*?```(?:json)?\s*([\s\S]*?)\s*```.*$/i, '$1')  // Markdown代码块
    .replace(/^\s*(?:const|let|var)\s+\w+\s*=\s*([\s\S]*?)(?:;|\s*)$/i, '$1')  // 变量声明
    .replace(/^(?:Here's|The)\s+(?:the\s+)?JSON.*?[:]\s*/i, '')  // 常见前缀
    .trim();

  // 优化的边界检测算法...
  // 详细实现见源码
}
```

### 2. 系统提示处理

#### 系统消息提取
```javascript
// 文件: src/ai-providers/gemini-cli.js:96-119

_extractSystemMessage(messages, options = {}) {
  const systemMessages = messages.filter((msg) => msg.role === 'system');
  const nonSystemMessages = messages.filter((msg) => msg.role !== 'system');

  let systemPrompt = systemMessages.length > 0 
    ? systemMessages.map((msg) => msg.content).join('\n\n')
    : undefined;

  // 添加JSON强制执行提示
  if (options.enforceJsonOutput) {
    const jsonEnforcement = this._getJsonEnforcementPrompt();
    systemPrompt = systemPrompt 
      ? `${systemPrompt}\n\n${jsonEnforcement}`
      : jsonEnforcement;
  }

  return { systemPrompt, messages: nonSystemMessages };
}
```

### 3. 错误处理和重试机制

#### 自动重试逻辑
```javascript
// 文件: src/ai-providers/gemini-cli.js:569-654

async generateObject(params) {
  try {
    // 首先尝试标准方法
    return await super.generateObject(params);
  } catch (error) {
    // 如果是JSON解析错误，尝试手动提取
    if (error.message?.includes('JSON') || error.message?.includes('parse')) {
      // 手动JSON提取和解析逻辑
      const extractedJson = this.extractJson(result.rawResponse.text);
      try {
        result.object = JSON.parse(extractedJson);
        return result;
      } catch (parseError) {
        // 详细错误报告...
      }
    }
    throw error;
  }
}
```

### 4. 模型验证逻辑

#### 提供商特定验证
```javascript
// 文件: scripts/modules/task-manager/models.js:512-530

} else if (providerHint === CUSTOM_PROVIDERS.GEMINI_CLI) {
  // Gemini CLI提供商验证
  determinedProvider = CUSTOM_PROVIDERS.GEMINI_CLI;
  
  const geminiCliModels = availableModels.filter(
    (m) => m.provider === 'gemini-cli'
  );
  const geminiCliModelData = geminiCliModels.find(
    (m) => m.id === modelId
  );
  
  if (geminiCliModelData) {
    modelData = geminiCliModelData;
    report('info', `Setting Gemini CLI model '${modelId}'.`);
  } else {
    warningMessage = `Warning: Gemini CLI model '${modelId}' not found in supported models. Setting without validation.`;
    report('warn', warningMessage);
  }
}
```

## 扩展开发指南

### 1. 添加新的Gemini模型

#### 步骤1: 更新支持的模型列表
```json
// 文件: scripts/modules/supported-models.json

{
  "gemini-cli": [
    {
      "id": "gemini-3.0-pro",         // 新模型ID
      "swe_score": 0.75,              // 性能评分
      "cost_per_1m_tokens": { 
        "input": 0, 
        "output": 0 
      },
      "allowed_roles": ["main", "fallback", "research"],
      "max_tokens": 100000,           // 最大令牌数
      "supported": true
    }
  ]
}
```

#### 步骤2: 测试新模型
```bash
# 测试新模型配置
task-master models --set-main gemini-3.0-pro --gemini-cli

# 验证配置
task-master models

# 测试基本功能
task-master add-task --prompt="测试新模型"
```

### 2. 自定义认证方法

#### 扩展认证类型
```javascript
// 文件: src/ai-providers/gemini-cli.js

async getClient(params) {
  await loadGeminiCliModule();
  
  let authOptions = {};
  
  // 添加新的认证类型
  if (params.authType === 'service-account') {
    authOptions = {
      authType: 'service-account',
      keyFile: params.keyFile || process.env.GOOGLE_APPLICATION_CREDENTIALS
    };
  } else if (params.authType === 'enterprise-sso') {
    authOptions = {
      authType: 'enterprise-sso',
      domain: params.domain,
      ssoEndpoint: params.ssoEndpoint
    };
  } else {
    // 默认认证逻辑...
  }
  
  return createGeminiProvider(authOptions);
}
```

### 3. 自定义提示工程

#### 特定任务的提示优化
```javascript
// 文件: src/ai-providers/gemini-cli.js

_getTaskSpecificPrompt(taskType) {
  const prompts = {
    'code-generation': `
你是一个专业的代码生成助手。请严格按照以下要求：
1. 生成清晰、可读的代码
2. 包含适当的注释
3. 遵循最佳实践
4. 返回完整的可执行代码
`,
    'task-breakdown': `
你是一个项目管理专家。将复杂任务分解为具体的子任务：
1. 每个子任务应该是具体可执行的
2. 包含清晰的验收标准
3. 按逻辑顺序排列
4. 估算所需时间
`,
    'research': `
你是一个研究分析专家。请提供深入的分析：
1. 全面覆盖相关信息
2. 提供可靠的数据来源
3. 包含多角度的观点
4. 结论明确具体
`
  };
  
  return prompts[taskType] || '';
}
```

### 4. 性能优化

#### 缓存机制
```javascript
// 添加响应缓存
class GeminiCliProvider extends BaseAIProvider {
  constructor() {
    super();
    this.responseCache = new Map();
    this.cacheTimeout = 5 * 60 * 1000; // 5分钟
  }
  
  async generateText(params) {
    const cacheKey = this._getCacheKey(params);
    const cached = this.responseCache.get(cacheKey);
    
    if (cached && Date.now() - cached.timestamp < this.cacheTimeout) {
      return cached.response;
    }
    
    const response = await super.generateText(params);
    
    this.responseCache.set(cacheKey, {
      response,
      timestamp: Date.now()
    });
    
    return response;
  }
  
  _getCacheKey(params) {
    return crypto.createHash('sha256')
      .update(JSON.stringify({
        modelId: params.modelId,
        messages: params.messages,
        temperature: params.temperature
      }))
      .digest('hex');
  }
}
```

### 5. 调试和监控

#### 详细日志配置
```javascript
// 扩展日志功能
import { log } from '../../scripts/modules/utils.js';

class GeminiCliProvider extends BaseAIProvider {
  async generateText(params) {
    const startTime = Date.now();
    
    log('debug', `[Gemini CLI] Starting text generation`, {
      modelId: params.modelId,
      messageCount: params.messages.length,
      temperature: params.temperature,
      maxTokens: params.maxTokens
    });
    
    try {
      const result = await super.generateText(params);
      const duration = Date.now() - startTime;
      
      log('info', `[Gemini CLI] Text generation completed`, {
        duration: `${duration}ms`,
        inputTokens: result.usage?.inputTokens,
        outputTokens: result.usage?.outputTokens,
        totalTokens: result.usage?.totalTokens
      });
      
      return result;
    } catch (error) {
      const duration = Date.now() - startTime;
      
      log('error', `[Gemini CLI] Text generation failed`, {
        duration: `${duration}ms`,
        error: error.message,
        modelId: params.modelId
      });
      
      throw error;
    }
  }
}
```

## 总结

Gemini CLI 提供商是 Task Master 中一个功能丰富且高度可定制的组件。通过理解其源代码结构和实现机制，开发者可以：

1. **灵活配置** - 支持OAuth和API密钥两种认证方式
2. **智能处理** - 内置JSON检测和提取算法
3. **错误恢复** - 完善的重试和错误处理机制
4. **扩展能力** - 易于添加新模型和自定义功能
5. **性能优化** - 可添加缓存和监控机制

这个实现为其他AI提供商的集成提供了一个很好的参考模板，展示了如何在统一的接口下处理不同提供商的特殊需求。

---

*本文档基于当前源代码版本编写，可能会随着代码更新而需要调整。建议定期查看最新的源代码实现。*