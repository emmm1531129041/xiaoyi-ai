# 🤖 基于 Spring AI 的智能助手

> **用 Spring AI 构建的文档问答与对话助手。** 上传文档后可直接提问，也支持多轮聊天、按需联网搜索和可中断的流式回复。

`Java` · `Spring Boot` · `Spring AI` · `MySQL` · `Redis` · `Reactor`

![问答流程：接收消息、组装上下文、流式生成、保存与收尾](docs/assets/chat-flow.svg)

## ✨ 功能

- 📄 **附件问答**：上传文档后，提取文本作为本次回答的上下文，不自动加入知识库。
- 🔎 **知识库检索（RAG）**：启动时将尚未导入的预置资料分块并写入 Redis 向量库；提问时检索相关片段，作为模型回答的参考。
- 💬 **多轮对话**：MySQL 保存聊天记录，按会话恢复近期消息，避免把不同会话的历史混用。
- 🧰 **工具调用**：模型可以选择查询天气或搜索网页，Java 执行工具并将结果交回模型。
- ⚡ **流式输出**：SSE 逐段推送回复。同一会话发送新问题时，旧生成会被取消；未完成的回复不会写入历史。

## 🔍 两个实现细节

**中断不等于不会走完成回调。** `takeUntilOther` 取消上游时，下游仍可能收到完成信号，所以保存回复前再检查取消标记。收尾时从 MySQL 重建会话记忆，再释放生成任务。

**历史记录与知识检索分开。** MySQL 管会话历史；Redis 管预置知识库的文档向量。知识库检索配置为 Top K = 4、相似度阈值 = 0.65。

## 📂 源码入口

- [聊天请求与流式处理](xiaoyi-ai/src/main/java/org/example/controller/ChatController.java) · [会话生成协调](xiaoyi-ai/src/main/java/org/example/service/ConversationGenerationCoordinator.java)
- [对话记忆与工具配置](xiaoyi-ai/src/main/java/org/example/config/ChatClientConfig.java) · [知识库分块与检索配置](xiaoyi-ai/src/main/java/org/example/config/KnowledgeBaseConfig.java)
- [附件问答入口](xiaoyi-ai/src/main/java/org/example/controller/DocumentAnalysisController.java) · [预置知识库导入](xiaoyi-ai/src/main/java/org/example/knowledge/KnowledgeBootstrapRunner.java)
