# 企业知识库 RAG Demo



- TXT、Markdown、PDF、DOCX 文档解析
- Chunk 切分和 Overlap
- OpenAI 兼容接口生成 Embedding
- FAISS 余弦相似度检索
- jieba + BM25 关键词检索
- Hybrid Search 加权合并与去重
- 基于知识库上下文的大模型回答
- FastAPI 接口
- SSE 流式输出
- 原生 HTML 聊天页面
- 召回来源和分数展示
- 本地索引持久化

## Windows 快速运行

### 1. 安装

双击：

```text
setup_windows.bat
```

脚本会创建 `.venv`、安装依赖，并复制出 `.env`。

### 2. 填写 API Key

打开 `.env`：

```env
OPENAI_API_KEY=你的阿里云百炼API_KEY
OPENAI_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
CHAT_MODEL=qwen-plus
EMBEDDING_MODEL=text-embedding-v4
```

### 3. 启动

双击：

```text
run_windows.bat
```

浏览器打开：

```text
http://127.0.0.1:8000
```

接口文档：

```text
http://127.0.0.1:8000/docs
```

## 第一次测试

1. 启动项目。
2. 上传 `data/公司请假与报销制度.txt`。
3. 提问：`员工申请年假需要提前多久？`
4. 再提问：`报销金额超过五千元由谁审批？`

## 完整数据流

### 文档入库

```text
上传文件
  -> document_parser.py 解析正文
  -> text_splitter.py 切成 Chunk
  -> embedding_service.py 调用 Embedding 模型
  -> knowledge_base.py 保存 Chunk 和向量
  -> FAISS 建立向量索引
```

### 用户问答

```text
用户问题
  -> 问题生成 Embedding
  -> FAISS 向量召回
  -> jieba + BM25 关键词召回
  -> 两路结果合并、去重、加权排序
  -> TopK Chunk 拼接为上下文
  -> 大模型严格根据上下文回答
  -> SSE 逐段返回前端
```

## 文件职责

| 文件 | 职责 |
|---|---|
| `app/config.py` | 读取环境变量和项目参数 |
| `app/document_parser.py` | 解析 TXT、MD、PDF、DOCX |
| `app/text_splitter.py` | 文本切分和重叠 |
| `app/embedding_service.py` | 调用 Embedding 模型 |
| `app/knowledge_base.py` | 保存 Chunk、向量和 FAISS 索引 |
| `app/retrieval_service.py` | FAISS、BM25、Hybrid Search |
| `app/llm_service.py` | 普通和流式大模型调用 |
| `app/rag_service.py` | 组织检索结果、Prompt 和回答 |
| `app/main.py` | FastAPI 路由和 SSE |
| `static/index.html` | 上传和聊天页面 |

## 本地持久化

运行后会在 `storage` 目录生成：

- `chunks.json`：Chunk 原文和元数据
- `embeddings.npy`：向量矩阵
- `faiss.index`：FAISS 索引
- `index_meta.json`：索引模型和维度信息

同名文件重新上传时会替换旧版本，避免重复召回。

## 当前版本的边界

这是教学和简历 Demo，不是完整生产系统，暂未加入：

- 用户登录、权限隔离和审计日志
- MySQL、PGVector 或 Milvus
- Rerank 模型
- OCR 扫描 PDF
- 文档版本管理
- 异步任务队列
- 自动化 RAG 评估
- Docker 和 Nginx 部署

## 你需要亲自完成的修改

完成下面四项后，这个项目才真正开始变成你的项目：

1. 把 `top_k` 从 5 改成 3，并观察召回变化。
2. 修改 `VECTOR_WEIGHT` 和 `KEYWORD_WEIGHT`。
3. 修改 RAG System Prompt。
4. 给来源展示增加 `document_id`。

## 常见问题

### 上传 PDF 后提示没有文本

它可能是扫描版 PDF。当前使用 `pypdf` 提取文字，没有接 OCR。

### 修改 Embedding 模型后报维度不一致

删除 `storage` 目录里的索引文件，再重新上传文档。

### 页面能打开，但上传时报 API Key 错误

检查 `.env` 是否存在、Key 是否正确，并重启服务。

### `faiss-cpu` 安装失败

建议使用 64 位 Python 3.11 或 3.12，并先升级 pip：

```bash
python -m pip install --upgrade pip
```
