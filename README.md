# Hi，我是 yuyuyu-1231 👋

**AI 应用开发** · RAG / Agent / 工具编排  
📍 北京　|　寻找 AI 应用开发实习

我独立完成了企业知识库问答 Agent **kb-agent**：从 PDF/表格解析、章节感知分块、RAG 检索、Prompt，到 ReAct 工具调用、MCP 和自动评测，整条链路都是自己写的。我也能用 Python 写数据处理和自动校验脚本。

## 🚀 代表项目

### [kb-agent](https://github.com/yuyuyu-1231/kb-agent) · 企业知识库问答 Agent

让员工用自然语言问公司制度：回答带原文页码和引用；检索两次仍找不到依据时，不硬答，而是自动创建工单转人工，并把查过什么写进工单。

- **RAG + Agent**：Qdrant 向量检索、BM25 混合检索、ReAct 工具调用、MCP 工具接入
- **工程可靠性**：四级上下文裁剪、三重熔断、SSE 流式输出
- **评估**：181 条评估集（另有 15 条表格专项）；主集 Recall@5 98.8%、引用准确率 100%
- **测试**：314 个自动化测试通过

`Python` `FastAPI` `Qdrant` `Redis` `MySQL` `MCP` `Docker`

🔗 [在线 Demo](https://myenzhe.com)（口令请私信） · [源码](https://github.com/yuyuyu-1231/kb-agent)

### [CookRAG](https://github.com/yuyuyu-1231/CookRAG) · 菜谱智能问答系统

RAG + Graph RAG 实践项目：FAISS 向量检索 + BM25 + RRF 重排，Neo4j 知识图谱，智能路由，Kimi 生成回答。

`Python` `LangChain` `FAISS` `BM25` `Neo4j`

## 🧰 技术栈

Python · FastAPI · RAG · ReAct · MCP · Qdrant · Redis · MySQL · Docker  
数据处理 · 自动化校验脚本 · pytest

## 📫 联系我

想聊 AI 应用开发实习，欢迎 GitHub 私信或提 Issue。
