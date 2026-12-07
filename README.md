# 小艺 AI · Spring AI 智能助手

**文档问答 · 模型工具调用 · 多轮会话 · 可中断的流式输出**

一个用 Java / Spring Boot 构建的 AI 应用。上传文档后可以基于资料提问，也可以直接聊天；模型可按需调用天气查询或联网搜索。

## ✦ 功能一览

| 功能 | 实现 |
| --- | --- |
| 📄 知识库问答 | 文档解析、文本分块、Embedding 和 Redis 向量检索 |
| 🗨️ 多轮对话 | MySQL 持久化聊天记录，按会话恢复近期消息并加入模型上下文 |
| 🧰 工具调用 | 注册天气查询与联网搜索工具；模型选择工具，Java 执行并回传结果 |
| ⚡ 流式交互 | Reactor + SSE 逐段推送回复；同会话的新请求可以中断旧生成 |

## ⤷ 一条消息怎么走

```mermaid
flowchart TD
    U["用户发送消息"] --> C["会话协调：等待旧生成清理"]
    C --> M["从 MySQL 恢复历史并保存本次用户消息"]
    M --> A["ChatClient：注入会话历史和检索资料"]
    A --> L["调用大模型"]
    L -->|按需| T["Java 执行天气查询或联网搜索"]
    T -->|结果回传| L
    L --> S["SSE 逐段推送到前端"]
    S -->|正常结束且未取消| D["将完整回复写入 MySQL"]
    classDef entry fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    classDef model fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef storage fill:#D1FAE5,stroke:#059669,color:#064E3B
    class U,C,S entry
    class A,L,T model
    class M,D storage
```

**为什么完成回调还要判断取消？** Reactor 的 `takeUntilOther` 可以取消上游，同时让下游收到完成信号。项目在 `doOnComplete` 中再检查 `isCancelled()`，因此不会把被取消的半截回复写进历史。收尾时从 MySQL 重建会话记忆，再释放任务，让下一次生成使用已持久化的记录。

## ◈ 文档怎么变成回答

```mermaid
flowchart TD
    subgraph ING["文档入库"]
        F["上传文档"] --> P["解析并分块"] --> E["Embedding"] --> R[("Redis 向量库")]
    end
    subgraph ASK["提问时检索"]
        Q["用户问题"] --> V["按语义相似度检索"]
        V --> H["将检索片段加入模型请求"]
    end
    R -.-> V
    classDef source fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    classDef index fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef answer fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    class F,P,Q source
    class E,R index
    class V,H answer
```

`QuestionAnswerAdvisor` 的检索配置为 **Top K = 4、相似度阈值 = 0.65**。检索资料为空或不相关时，提示词要求模型按通用问答处理，不把推断说成文档结论。

## ⌘ 源码入口

| 想看什么 | 从哪里读 |
| --- | --- |
| 请求入口、流式推送与保存回复 | [ChatController · streamChat](xiaoyi-ai/src/main/java/org/example/controller/ChatController.java) |
| 同会话任务如何替换与收尾 | [ConversationGenerationCoordinator](xiaoyi-ai/src/main/java/org/example/service/ConversationGenerationCoordinator.java) · [ConversationGenerationFinalizer](xiaoyi-ai/src/main/java/org/example/service/ConversationGenerationFinalizer.java) |
| 对话记忆和工具如何装配 | [ChatClientConfig](xiaoyi-ai/src/main/java/org/example/config/ChatClientConfig.java) |
| 文档分块与检索配置 | [KnowledgeBaseConfig](xiaoyi-ai/src/main/java/org/example/config/KnowledgeBaseConfig.java) |

**技术栈：** Java · Spring Boot · Spring AI · MySQL · Redis VectorStore · Reactor · SSE

**实现范围：** 已实现模型按需调用天气和联网搜索工具；不包含通用多步任务规划或工作流编排。
