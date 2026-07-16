# MedNexus Project Run Guide

Last updated: 2026-05-29

## 1. Project Overview

MedNexus is a local GraphRAG-based medical knowledge graph platform for teaching and learning. The backend is a FastAPI service in `server.py`; the frontend is a static single-page HTML app in `index.html`.

The current app supports:

- TXT knowledge-base upload and full reindexing.
- Student learning mode and teacher teaching mode.
- GraphRAG Q&A through `/ask`.
- Structured source evidence with original text snippets.
- Full 3D knowledge graph and answer-related subgraphs.
- Graph search, node details, neighboring relationships, and answer entity click-through.

Main backend functions:

- `/ask`: runs `graphrag query`, supports `mode=student|teacher`, and returns `answer`, `raw_answer`, and `references`.
- `/graph-data`: reads GraphRAG parquet artifacts from `output/` and returns graph nodes and links for the 3D graph view.
- `/health`: checks backend, GraphRAG CLI, Ollama, and GraphRAG index status.
- `/kb/*`: manages uploaded TXT files, reindexing, reindex status, and index records.

## 2. Environment Requirements

- Windows PowerShell
- Python 3.12 recommended
- Ollama running locally
- Existing GraphRAG index files in `output/`
- Browser internet access for `https://unpkg.com/3d-force-graph` unless the library is vendored locally later

This project already contains a local virtual environment at `.venv/`. Prefer using it because the system Python may not have the required packages.

## 3. First-Time Setup

From the project root:

```powershell
cd D:\MedNexus_Project
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

If you want to create a fresh environment:

```powershell
cd D:\MedNexus_Project
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 4. Ollama Setup

Start Ollama first, either by opening the Ollama desktop app or running:

```powershell
ollama serve
```

Check that Ollama is reachable:

```powershell
Invoke-RestMethod http://127.0.0.1:11434/api/tags
```

The current `settings.yaml` uses Ollama for embeddings:

```text
nomic-embed-text
```

If the model is missing, pull it:

```powershell
ollama pull nomic-embed-text
```

The chat model is configured as DashScope `qwen-plus`. If the DashScope account is unavailable, GraphRAG queries may fail even when Ollama is running.

## 5. GraphRAG Index

The expected index artifacts are:

- `output/entities.parquet`
- `output/relationships.parquet`
- `output/community_reports.parquet`
- `output/text_units.parquet`
- `output/documents.parquet`
- `output/lancedb/`

You do not need to reindex for normal querying if these files remain present.

If you replace `input/data.txt` or need to rebuild the index manually:

```powershell
cd D:\MedNexus_Project
.\.venv\Scripts\graphrag.exe index --root .
```

The current indexing prompts are tuned to:

- extract Chinese medical entity names,
- use medical entity types such as `疾病`, `症状`, `药物`, `治疗`, `检查`, `身体部位`, `过敏原`, `食物`,
- keep English terms only as aliases or explanatory text,
- generate Chinese entity descriptions and community reports.

## 6. Start Backend

Use the virtual environment Python:

```powershell
cd D:\MedNexus_Project
.\.venv\Scripts\python.exe server.py
```

The backend listens on:

```text
http://127.0.0.1:8000
```

Do not use plain `python server.py` unless your system Python has the dependencies installed.

## 7. Open Frontend

After the backend starts, open:

```text
D:\MedNexus_Project\index.html
```

The frontend calls:

- `http://127.0.0.1:8000/health`
- `http://127.0.0.1:8000/kb/*`
- `http://127.0.0.1:8000/ask`
- `http://127.0.0.1:8000/graph-data`
- `http://127.0.0.1:8000/static/ncu.png`

The 3D graph view loads `3d-force-graph` from `https://unpkg.com/3d-force-graph`, so the browser needs internet access for the graph component.

## 8. Using Teacher/Student Modes

The top of the chat area has two modes:

- `学生学习模式`: for concept explanation, knowledge linkage, review outlines, and self-test questions.
- `教师教学模式`: for teaching outlines, key/difficult point extraction, case discussion design, and exercises.

The mode is sent to `/ask` as:

```json
{
  "query": "请解释食物过敏",
  "method": "local",
  "mode": "student"
}
```

or:

```json
{
  "query": "请生成一节食物过敏的教学大纲",
  "method": "local",
  "mode": "teacher"
}
```

If `mode` is omitted, the backend defaults to `student`.

## 9. Knowledge Base Management and TXT Reindexing

The left sidebar in `index.html` is the knowledge-base management panel.

Current limits:

- Only `.txt` files are supported.
- One uploaded file must be 10MB or smaller.
- PDF, Word, Markdown, CSV, and other formats are rejected in this version.

Uploaded original files are saved here:

```text
input/uploads/
```

Before indexing, the backend preprocesses uploaded text without using an LLM:

- decodes text with `utf-8-sig`, `utf-8`, `gb18030`, or `gbk`,
- normalizes newlines,
- trims line whitespace,
- removes conservative page-number/separator/web-noise lines,
- conservatively joins broken Chinese paragraph lines,
- removes exactly duplicated paragraphs,
- writes every source with a marker such as `# Source File: food_allergy.txt`.

Processed source text is written into:

```text
input/data.txt
```

Processed per-file copies are saved in:

```text
input/processed/
```

To rebuild the graph from the UI:

1. Upload one or more `.txt` files in the left sidebar.
2. Click `构建知识图谱 / 重新索引`.
3. Wait for the status to change from `正在索引` to `索引完成`.
4. Refresh or reopen the graph if needed.

Before each reindex, the old index and input are backed up under:

```text
backups/reindex_<timestamp>/
  output/
  cache/
  input_data.txt
```

Each reindex has a log file:

```text
logs/reindex_<timestamp>.log
```

Index records are stored in:

```text
index_records/records.json
```

The current knowledge-base state is stored in:

```text
index_records/state.json
```

Historical records can be viewed and deleted from the left sidebar. Deleting a record removes the JSON record and its log file, but keeps the backup directory by default. The current active index record cannot be deleted from the UI.

## 10. Source Evidence

GraphRAG answers may contain raw citation markers such as:

```text
[Data: Sources (83, 176, 184); Reports (1)]
[Data: Entities (154); Sources (7, 80, 88)]
```

The backend parses these citations and returns structured `references`.

When a user clicks `来源证据` in an answer:

- If `Sources` can be mapped to `output/text_units.parquet`, the modal shows `参考原文`.
- If no source text can be directly mapped, the system uses the answer snippet before the citation to search `text_units.parquet` and shows `可能相关原文` with confidence.
- Raw GraphRAG citation text is preserved under `高级图谱证据`.

The fallback similarity result is a learning/debugging aid. A low-confidence result does not mean strict citation support.

## 11. Knowledge Graph Usage

The frontend has three graph entry paths:

- Top `🌌 知识图谱`: opens the full graph.
- Clicking a highlighted entity in an answer: opens the full graph and focuses that entity.
- `🕸️ 查看相关图谱` at the bottom of an AI answer: opens an answer-related subgraph.

In subgraph mode:

- The graph is built from entities matched in the answer and source snippets.
- The badge `当前显示：本回答相关图谱` appears in the graph toolbar.
- Click `显示全部图谱` to return to the full graph.

Graph search behavior:

- Full graph mode searches full graph nodes.
- Subgraph mode searches only the currently displayed subgraph nodes.
- Search fields include `id/name/label/title/group/type/description`.
- Results are relevance-ranked and capped at 30 entries.
- Search result clicks use `data-node-id` event delegation to avoid special-character issues.

## 12. Common Errors

## 多格式文档转 TXT 工具

该工具用于将 PDF、DOCX、Markdown、HTML 转换为 TXT。它是 MedNexus 主系统的前置辅助工具，不直接触发 GraphRAG 索引，也不直接写入 `input/data.txt`。转换后的 TXT 需要手动上传到原有知识库管理模块。

支持格式：

- `.pdf`
- `.docx`
- `.md` / `.markdown`
- `.html` / `.htm`

启动方式：

```powershell
cd D:\MedNexus_Project
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe document_converter\converter_server.py
```

浏览器访问：

```text
http://127.0.0.1:8010
```

也可以使用 uvicorn 启动：

```powershell
.\.venv\Scripts\uvicorn.exe document_converter.converter_server:app --host 127.0.0.1 --port 8010
```

使用流程：

1. 打开转换工具网站。
2. 上传 PDF、DOCX、Markdown 或 HTML 文件。
3. 点击开始转换。
4. 预览转换结果。
5. 下载 TXT。
6. 打开 MedNexus 主系统。
7. 在左侧知识库管理模块上传 TXT。
8. 点击重新索引，构建新的知识图谱。

当前限制：

- 扫描版 PDF 暂不支持 OCR。
- 图片内容暂不提取。
- 复杂表格和双栏论文可能出现文本顺序不准确。
- 该工具只负责格式转换，不直接触发 GraphRAG 索引。

## 多轮对话记忆

系统现在支持基于 `session_id` 的轻量级短期对话记忆。前端会自动生成并保存一个本地 `session_id`，后端按会话保存用户问题和 AI 回答摘要。后续提问时，系统会参考最近几轮上下文来理解“它”“继续讲”“上面那个”等连续追问。

保存位置：

```text
conversation_records/session_<session_id>.json
```

使用方式：

1. 正常启动后端并打开 `index.html` 使用问答。
2. 前端会自动生成 `session_id`，刷新页面后默认延续同一会话。
3. 左侧栏“知识库管理”下方有“对话记录管理”，可通过鼠标滚轮在左侧栏查看两个模块。
4. 对话记录管理支持继续旧会话、查看会话摘要详情、删除历史会话、刷新记录。
5. 点击“新建对话”会生成新的 `session_id`，旧会话仍保存在历史列表中。
6. 点击“清空上下文”会调用 `/conversation/clear`，不更换 `session_id`，只清空当前会话历史。

限制：

- 当前不是长期用户画像记忆。
- 当前只保存用户问题和回答前 300 字摘要，不保存完整回答。
- 每次最多参考最近 5 轮上下文。
- 每个 session 文件最多保留最近 50 轮。
- 后端重启不影响 JSON 文件保存，但用户新建对话后会使用新的 `session_id`。
- 该功能只影响查询阶段，不影响 GraphRAG 索引。

### Server connection failed

Check that the backend is running:

```powershell
Get-NetTCPConnection -LocalPort 8000
Invoke-RestMethod http://127.0.0.1:8000/health
Invoke-RestMethod http://127.0.0.1:8000/graph-data
```

Start it with:

```powershell
.\.venv\Scripts\python.exe server.py
```

### Port 8000 is occupied

Find the process:

```powershell
Get-NetTCPConnection -LocalPort 8000 | Select-Object LocalAddress,LocalPort,State,OwningProcess
```

Then stop the old server process or change the port in `server.py` and the frontend API base.

### Ollama is not running

Check:

```powershell
Invoke-RestMethod http://127.0.0.1:11434/api/tags
```

If it fails, open Ollama or run `ollama serve`.

### Model is missing

For the current embedding model:

```powershell
ollama pull nomic-embed-text
```

### GraphRAG index files are missing

Check:

```powershell
Get-ChildItem output
```

If `entities.parquet`, `relationships.parquet`, or `lancedb/` are missing, rebuild:

```powershell
.\.venv\Scripts\graphrag.exe index --root .
```

### Source evidence cannot show original text

Check whether `output/text_units.parquet` exists. Direct source mapping depends on this file.

If only `Reports` or `Entities` appear in the GraphRAG citation, the app falls back to answer-snippet similarity search. If no sufficiently similar text unit is found, the modal will only show the raw `高级图谱证据`.

### Graph search cannot find a node

Check whether the graph is currently in subgraph mode. In subgraph mode, search only covers current subgraph nodes. Click `显示全部图谱` and search again to search the full graph.

### Graph component does not load

The graph library is loaded from:

```text
https://unpkg.com/3d-force-graph
```

If the browser cannot access the internet, the graph component may fail to load. Future offline demos should vendor this dependency locally.

### Python dependency missing

Use the bundled virtual environment:

```powershell
.\.venv\Scripts\python.exe server.py
```

Or reinstall dependencies:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### GraphRAG query reports DashScope access denied

The current chat model in `settings.yaml` is `qwen-plus` via DashScope. If the account has arrears, invalid credentials, or no access, `/ask` can connect to the backend but GraphRAG will return a provider error.

Fix options:

- Update the DashScope API key/account in `settings.yaml`.
- Or reconfigure `default_chat_model` to a local Ollama OpenAI-compatible model such as `qwen:7b` if your GraphRAG version and model quality are acceptable.

### Answers are in English

`server.py` appends Simplified Chinese and role-mode instructions to every `/ask` request. Restart the backend after code changes:

```powershell
.\.venv\Scripts\python.exe server.py
```

If answers are still mostly English, update the GraphRAG prompt files under `prompts/` to require Chinese output more strongly.
