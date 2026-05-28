# Spring AI 核心概念详解

## 一、Advisor（顾问/拦截器）

### 1.1 什么是 Advisor？

**Advisor** 是 Spring AI 中的**拦截器模式**实现，类似于 Spring MVC 的拦截器或 AOP 切面。它可以在 LLM 调用的**前后**插入自定义逻辑。

**核心接口：**
```java
public interface Advisor {
    // 在请求发送到 LLM 之前执行
    AdvisedRequest adviseRequest(AdvisedRequest request, Map<String, Object> context);

    // 在 LLM 响应返回之后执行
    ChatResponse adviseResponse(ChatResponse response, Map<String, Object> context);

    // 执行顺序（数字越小越先执行）
    int getOrder();
}
```

---

### 1.2 Advisor 的作用

| 作用 | 说明 | 示例 |
|------|------|------|
| **请求增强** | 在请求发送前修改 prompt | 添加安全指令、格式化要求 |
| **响应处理** | 在响应返回后处理结果 | 日志记录、内容过滤 |
| **上下文管理** | 管理对话历史 | MessageChatMemoryAdvisor |
| **工具调用** | 支持 LLM 调用外部工具 | ToolCallAdvisor |
| **安全防护** | 敏感词过滤 | SafeGuardAdvisor |

---

### 1.3 常见的 Advisor 类型

#### **1. MessageChatMemoryAdvisor（对话历史管理）**

```java
MessageChatMemoryAdvisor memoryAdvisor = MessageChatMemoryAdvisor.builder(
    MessageWindowChatMemory.builder()
        .maxMessages(20)  // 最多保留 20 条消息
        .build()
).build();
```

**作用：**
- 自动管理对话历史
- 在每次请求时自动附加历史消息
- 限制历史消息数量，避免 token 超限

**工作流程：**
```
用户输入: "你好"
    ↓
Advisor 添加历史: []
    ↓
LLM 响应: "你好！有什么可以帮你的？"
    ↓
Advisor 保存历史: [user: "你好", assistant: "你好！..."]
    ↓
用户输入: "我叫张三"
    ↓
Advisor 添加历史: [user: "你好", assistant: "你好！...", user: "我叫张三"]
    ↓
LLM 响应: "你好，张三！"
```

---

#### **2. ToolCallAdvisor（工具调用支持）**

```java
ToolCallAdvisor toolCallAdvisor = ToolCallAdvisor.builder()
    .toolCallingManager(toolCallingManager)
    .conversationHistoryEnabled(true)
    .streamToolCallResponses(true)
    .build();
```

**作用：**
- 让 LLM 能够调用外部工具（Function Calling）
- 自动处理工具调用的请求和响应
- 支持流式工具调用

**工作流程：**
```
用户: "今天北京天气怎么样？"
    ↓
LLM 决定调用工具: getWeather(city="北京")
    ↓
ToolCallAdvisor 拦截并执行工具
    ↓
工具返回: {"temperature": 25, "condition": "晴"}
    ↓
ToolCallAdvisor 将结果返回给 LLM
    ↓
LLM 生成最终响应: "北京今天天气晴朗，温度 25 度。"
```

---

#### **3. SafeGuardAdvisor（敏感词过滤）**

```java
SafeGuardAdvisor safeGuardAdvisor = SafeGuardAdvisor.builder()
    .sensitiveWords(List.of("政治", "暴力"))
    .failureResponse("抱歉，我只能协助面试相关的任务。")
    .order(100)
    .build();
```

**作用：**
- 检测用户输入是否包含敏感词
- 如果包含，直接返回预设响应，不调用 LLM
- 节省 API 调用成本

**工作流程：**
```
用户输入: "帮我写一篇关于政治的文章"
    ↓
SafeGuardAdvisor 检测到敏感词 "政治"
    ↓
直接返回: "抱歉，我只能协助面试相关的任务。"
    ↓
不调用 LLM
```

---

#### **4. SimpleLoggerAdvisor（日志记录）**

```java
SimpleLoggerAdvisor loggerAdvisor = new SimpleLoggerAdvisor();
```

**作用：**
- 记录每次 LLM 调用的请求和响应
- 便于调试和审计

**日志示例：**
```
[SimpleLoggerAdvisor] Request:
  System: 你是一个面试助手
  User: 请出一道 Java 面试题

[SimpleLoggerAdvisor] Response:
  Content: 请解释 Java 中的多态...
  Tokens: 150
```

---

### 1.4 Advisor 的执行顺序

```java
ChatClient client = ChatClient.builder(chatModel)
    .defaultAdvisors(
        safeGuardAdvisor,      // order = 100
        toolCallAdvisor,       // order = 200
        memoryAdvisor,         // order = 300
        loggerAdvisor          // order = 400
    )
    .build();
```

**执行流程：**
```
请求阶段（从小到大）:
  SafeGuardAdvisor (100) → ToolCallAdvisor (200) → MemoryAdvisor (300) → LoggerAdvisor (400)
    ↓
  发送到 LLM
    ↓
响应阶段（从大到小）:
  LoggerAdvisor (400) → MemoryAdvisor (300) → ToolCallAdvisor (200) → SafeGuardAdvisor (100)
```

---

## 二、ToolCallingManager（工具调用管理器）

### 2.1 什么是 ToolCallingManager？

**ToolCallingManager** 是 Spring AI 中管理**工具注册和调用**的核心组件。它负责：
1. 注册可用的工具（Function）
2. 将工具描述发送给 LLM
3. 执行 LLM 请求的工具调用
4. 将工具结果返回给 LLM

---

### 2.2 工作原理

```java
// 1. 定义工具
@Bean
public ToolCallback weatherTool() {
    return ToolCallback.builder()
        .name("getWeather")
        .description("获取指定城市的天气信息")
        .inputType(WeatherRequest.class)
        .function((WeatherRequest request) -> {
            // 调用天气 API
            return weatherService.getWeather(request.getCity());
        })
        .build();
}

// 2. 注册到 ToolCallingManager
@Bean
public ToolCallingManager toolCallingManager(List<ToolCallback> tools) {
    return ToolCallingManager.builder()
        .toolCallbacks(tools)
        .build();
}

// 3. 使用
ChatClient client = ChatClient.builder(chatModel)
    .defaultToolCallbacks(weatherTool())
    .build();

String response = client.prompt()
    .user("北京今天天气怎么样？")
    .call()
    .content();
```

---

### 2.3 完整的工具调用流程

```
1. 用户输入: "北京今天天气怎么样？"
    ↓
2. ChatClient 将可用工具描述发送给 LLM:
   {
     "tools": [
       {
         "name": "getWeather",
         "description": "获取指定城市的天气信息",
         "parameters": {
           "city": {"type": "string", "description": "城市名称"}
         }
       }
     ]
   }
    ↓
3. LLM 决定调用工具:
   {
     "tool_calls": [
       {
         "name": "getWeather",
         "arguments": {"city": "北京"}
       }
     ]
   }
    ↓
4. ToolCallingManager 执行工具:
   weatherService.getWeather("北京")
   → {"temperature": 25, "condition": "晴"}
    ↓
5. 将结果返回给 LLM:
   {
     "role": "tool",
     "name": "getWeather",
     "content": "{\"temperature\": 25, \"condition\": \"晴\"}"
   }
    ↓
6. LLM 生成最终响应:
   "北京今天天气晴朗，温度 25 度。"
```

---

### 2.4 在项目中的使用

**项目中的 SkillsTool：**

```java
@Bean("interviewSkillsToolCallback")
public ToolCallback interviewSkillsToolCallback() {
    return SkillsTool.builder()
        .addSkillsResource(skillsRootResource)
        .build();
}
```

**作用：**
- LLM 可以查询面试技能知识库
- 例如："Java 后端面试应该考察哪些知识点？"
- LLM 会调用 SkillsTool 查询 `resources/skills/java-backend/SKILL.md`

---

## 三、ObservationRegistry（可观测性注册中心）

### 3.1 什么是 ObservationRegistry？

**ObservationRegistry** 是 Spring Boot 3+ 中的**可观测性框架**（基于 Micrometer Observation API），用于统一管理：
- **Metrics（指标）** - 数值型数据（如调用次数、延迟）
- **Tracing（追踪）** - 分布式追踪（如 Zipkin、Jaeger）
- **Logging（日志）** - 结构化日志

---

### 3.2 在 Spring AI 中的作用

```java
OpenAiChatModel chatModel = new OpenAiChatModel(
    openAiApi,
    options,
    toolCallingManager,
    RetryUtils.DEFAULT_RETRY_TEMPLATE,
    observationRegistry  // 传入可观测性注册中心
);
```

**自动记录的指标：**
- `spring.ai.chat.client.calls` - LLM 调用次数
- `spring.ai.chat.client.tokens` - Token 使用量
- `spring.ai.chat.client.duration` - 调用延迟
- `spring.ai.chat.client.errors` - 错误次数

---

### 3.3 实际使用示例

**1. 配置 Micrometer：**
```yaml
management:
  metrics:
    export:
      prometheus:
        enabled: true
  endpoints:
    web:
      exposure:
        include: prometheus,health,metrics
```

**2. 查询指标：**
```bash
# 访问 Prometheus 端点
curl http://localhost:8080/actuator/prometheus

# 输出示例：
spring_ai_chat_client_calls_total{provider="dashscope",model="qwen3.5-flash"} 150
spring_ai_chat_client_tokens_total{provider="dashscope",type="prompt"} 5000
spring_ai_chat_client_tokens_total{provider="dashscope",type="completion"} 3000
spring_ai_chat_client_duration_seconds_sum{provider="dashscope"} 45.2
```

**3. 在 Grafana 中可视化：**
- LLM 调用 QPS
- Token 消耗趋势
- 平均响应时间
- 错误率

---

### 3.4 分布式追踪

```java
// 启用追踪
@Bean
public ObservationRegistry observationRegistry() {
    ObservationRegistry registry = ObservationRegistry.create();
    registry.observationConfig()
        .observationHandler(new TracingObservationHandler());
    return registry;
}
```

**追踪链路示例：**
```
HTTP Request: POST /api/interview/question
  ↓ Span 1: InterviewController.getQuestion (100ms)
    ↓ Span 2: InterviewQuestionService.generateQuestion (80ms)
      ↓ Span 3: LlmProviderRegistry.getChatClient (5ms)
        ↓ Span 4: OpenAiChatModel.call (70ms)
          ↓ Span 5: HTTP POST https://dashscope.aliyuncs.com/... (65ms)
```

---

## 四、ToolCallback（工具回调）

### 4.1 什么是 ToolCallback？

**ToolCallback** 是 Spring AI 中定义**工具（Function）**的接口，它描述了：
1. 工具的名称和描述
2. 工具的输入参数类型
3. 工具的执行逻辑

---

### 4.2 定义 ToolCallback

```java
@Bean
public ToolCallback calculatorTool() {
    return ToolCallback.builder()
        .name("calculator")
        .description("执行数学计算")
        .inputType(CalculatorRequest.class)
        .function((CalculatorRequest request) -> {
            double result = switch (request.getOperation()) {
                case "add" -> request.getA() + request.getB();
                case "subtract" -> request.getA() - request.getB();
                case "multiply" -> request.getA() * request.getB();
                case "divide" -> request.getA() / request.getB();
                default -> throw new IllegalArgumentException("Unknown operation");
            };
            return new CalculatorResponse(result);
        })
        .build();
}

// 输入类型
record CalculatorRequest(String operation, double a, double b) {}

// 输出类型
record CalculatorResponse(double result) {}
```

---

### 4.3 使用 ToolCallback

```java
ChatClient client = ChatClient.builder(chatModel)
    .defaultToolCallbacks(calculatorTool())
    .build();

String response = client.prompt()
    .user("计算 123 + 456")
    .call()
    .content();

// LLM 会调用 calculator 工具
// 最终响应: "123 + 456 = 579"
```

---

### 4.4 项目中的 SkillsTool

```java
@Bean("interviewSkillsToolCallback")
public ToolCallback interviewSkillsToolCallback() {
    return SkillsTool.builder()
        .addSkillsResource(skillsRootResource)
        .build();
}
```

**SkillsTool 的作用：**
- 让 LLM 能够查询面试技能知识库
- 自动读取 `resources/skills/` 下的所有技能定义
- LLM 可以根据用户问题自动选择合适的技能

**示例对话：**
```
用户: "Java 后端面试应该考察哪些知识点？"
    ↓
LLM 决定调用 SkillsTool:
  getSkill(skillId="java-backend")
    ↓
SkillsTool 读取文件:
  resources/skills/java-backend/SKILL.md
    ↓
返回内容给 LLM:
  "Java 后端面试应考察：JVM、并发、Spring、数据库..."
    ↓
LLM 生成最终响应:
  "Java 后端面试主要考察以下知识点：
   1. JVM 原理和调优
   2. 并发编程（线程、锁、线程池）
   3. Spring 框架（IoC、AOP、事务）
   ..."
```

---

## 五、在项目中的综合应用

### 5.1 标准 ChatClient 配置

```java
private ChatClient createChatClient(String providerId) {
    // 1. 构建 ChatModel（传入 ToolCallingManager 和 ObservationRegistry）
    OpenAiChatModel chatModel = buildChatModel(providerId);

    // 2. 创建 Builder
    ChatClient.Builder builder = ChatClient.builder(chatModel);

    // 3. 添加 ToolCallback
    if (interviewSkillsToolCallback != null) {
        builder.defaultToolCallbacks(interviewSkillsToolCallback);
    }

    // 4. 添加 Advisors
    List<Advisor> advisors = buildDefaultAdvisors(providerId);
    // advisors 包含：
    // - ToolCallAdvisor（使用 ToolCallingManager）
    // - MessageChatMemoryAdvisor
    // - SimpleLoggerAdvisor
    // - SafeGuardAdvisor

    if (!advisors.isEmpty()) {
        builder.defaultAdvisors(advisors.toArray(new Advisor[0]));
    }

    return builder.build();
}
```

---

### 5.2 buildChatModel 方法

```java
private OpenAiChatModel buildChatModel(String providerId) {
    ProviderSnapshot config = loadProviderOrThrow(providerId);

    OpenAiApi openAiApi = ApiPathResolver.buildOpenAiApi(
        config.baseUrl(),
        config.apiKey()
    );

    OpenAiChatOptions options = OpenAiChatOptions.builder()
        .model(config.model())
        .temperature(0.2)
        .build();

    return new OpenAiChatModel(
        openAiApi,
        options,
        toolCallingManager,        // 工具调用管理器
        RetryUtils.DEFAULT_RETRY_TEMPLATE,
        observationRegistry != null
            ? observationRegistry
            : ObservationRegistry.NOOP  // 可观测性注册中心
    );
}
```

---

### 5.3 完整的调用链路

```
用户请求: "请出一道 Java 面试题"
    ↓
Controller → Service → LlmProviderRegistry.getChatClient("dashscope")
    ↓
从缓存获取或创建 ChatClient（包含 Advisors 和 ToolCallbacks）
    ↓
chatClient.prompt().user("请出一道 Java 面试题").call()
    ↓
Advisor 链（请求阶段）:
  1. SafeGuardAdvisor - 检查敏感词 ✓
  2. ToolCallAdvisor - 准备工具描述
  3. MessageChatMemoryAdvisor - 添加历史消息
  4. SimpleLoggerAdvisor - 记录请求日志
    ↓
发送到 LLM（DashScope）
    ↓
LLM 决定调用 SkillsTool:
  getSkill(skillId="java-backend")
    ↓
ToolCallingManager 执行 SkillsTool
    ↓
SkillsTool 读取 resources/skills/java-backend/SKILL.md
    ↓
返回结果给 LLM
    ↓
LLM 生成最终响应
    ↓
Advisor 链（响应阶段）:
  4. SimpleLoggerAdvisor - 记录响应日志
  3. MessageChatMemoryAdvisor - 保存对话历史
  2. ToolCallAdvisor - 处理工具调用结果
  1. SafeGuardAdvisor - 检查响应内容
    ↓
ObservationRegistry 记录指标:
  - spring.ai.chat.client.calls +1
  - spring.ai.chat.client.tokens +150
  - spring.ai.chat.client.duration 1.2s
    ↓
返回给用户
```

---

## 六、总结对比

| 组件 | 作用 | 类比 | 项目中的使用 |
|------|------|------|--------------|
| **Advisor** | 拦截器，在 LLM 调用前后插入逻辑 | Spring MVC 拦截器 | ToolCallAdvisor、MemoryAdvisor、SafeGuardAdvisor |
| **ToolCallingManager** | 管理工具注册和调用 | Spring Bean 容器 | 管理 SkillsTool |
| **ObservationRegistry** | 可观测性（指标、追踪、日志） | Prometheus + Zipkin | 记录 LLM 调用指标 |
| **ToolCallback** | 定义具体的工具 | Spring @Bean | SkillsTool（回调工具集） |

---

