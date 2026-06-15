# MCP 数据源对接配置

## 已接入

### 1. GitHub MCP（已配置）

- 用途：代码仓库管理、Issue 追踪、PR 管理、文件推送
- 能力：创建仓库、推送文件、管理 Issue/PR、代码搜索
- 状态：✅ 已就绪

## 待接入

### 2. 政府公开数据

**数据源列表：**

| 数据源 | 地址 | 数据类型 | 对接方式 |
| :--- | :--- | :--- | :--- |
| 国家数据局 | https://www.ndata.gov.cn | 数据资源调查报告、政策文件 | 定期爬取/手动下载 |
| 工信部 | https://www.miit.gov.cn | 产业政策、行业标准 | websearch + webfetch |
| 国家统计局 | https://www.stats.gov.cn | 宏观经济数据 | API 待确认 |
| 中国政府网 | https://www.gov.cn | 国务院政策、法规 | websearch + webfetch |

**对接策略：**
- 无公开 API 的站点：通过 `websearch` + `webfetch` 定期抓取
- 有 API 的站点：开发 MCP Server 封装
- 定期任务：每日 09:00 检查更新

### 3. 行业资讯源

**数据源列表：**

| 数据源 | 地址 | 数据类型 | 对接方式 |
| :--- | :--- | :--- | :--- |
| AIbase | https://www.aibase.cn | AI 行业动态 | websearch + webfetch |
| 机器之心 | https://www.jiqizhixin.com | AI 技术报道 | websearch + webfetch |
| 量子位 | https://www.qbitai.com | AI 产业新闻 | websearch + webfetch |
| AI-bot | https://ai-bot.cn | AI 工具与应用 | websearch + webfetch |
| 经济观察报 | https://www.eeo.com.cn | 财经/科技 | websearch + webfetch |
| 21世纪经济报道 | https://21cbh.com | 深度产业分析 | websearch + webfetch |

**对接策略：**
- 已有定时任务每日 09:00 抓取
- 数据写入 `data/raw/` 目录
- 处理后写入 `data/processed/` 目录

### 4. 企业内部数据

**数据源列表：**

| 数据源 | 类型 | 对接方式 |
| :--- | :--- | :--- |
| 内部知识库 | 文档/标准草案 | 待确认接口 |
| 培训材料库 | PPT/视频/文档 | 本地文件管理 |
| 客户数据 | CRM 数据 | 待确认 |

**对接策略：**
- 本地文件：直接管理在项目目录
- API 接口：待用户提供接口信息后封装

## MCP Server 开发计划

如有需要，可基于以下框架开发自定义 MCP Server：

1. **数据资源 MCP Server**：封装国家数据局、统计局等公开数据接口
2. **资讯聚合 MCP Server**：统一查询多个行业资讯源
3. **内部知识 MCP Server**：对接内部知识库和文档系统

每个 MCP Server 按以下标准结构开发：
```
tools/mcp/{server-name}/
├── README.md        # 服务说明
├── server.py        # MCP Server 主程序
├── config.json      # 配置文件
└── requirements.txt # 依赖
```
