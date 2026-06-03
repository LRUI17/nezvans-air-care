# MCP 服务配置调研

**调研日期**：2026-04-10

---

## 已选方案

| MCP 服务 | 用途 | 包名 | 认证方式 | 状态 |
|---------|------|------|---------|------|
| **Firecrawl** | 网页抓取/竞品分析 | `firecrawl-mcp` (npx) | API Key (`fc-xxx`) | 优先配置 |
| **Notion** | 项目文档管理 | `@notionhq/notion-mcp-server` (npx) | Internal Integration Token (`ntn_xxx`) | 待配置 |
| **Google Sheets** | 众筹数据分析 | `mcp-google-sheets` (uvx) | Service Account JSON + Folder ID | 待配置 |

---

## Firecrawl 详情

- **免费额度**：500 credits（一次性，无需信用卡）
- **付费**：Hobby $16/月 (3K credits)、Standard $83/月 (100K credits)
- **8 个工具**：scrape / batch_scrape / crawl / map / search / extract / agent / interact
- **注意**：`interact` 和 `agent` 工具消耗 credits 较多；支持自托管绕过云端限制
- **申请地址**：https://www.firecrawl.dev/app/api-keys

## Notion 详情

- **官方维护**，22 个工具（页面/数据库 CRUD、搜索、评论等）
- **关键**：Token 不能自动访问所有内容，需在 Notion 中手动为每个页面/数据库添加集成连接
- **无删除能力**（Notion API 安全限制）
- **申请地址**：https://www.notion.so/profile/integrations

## Google Sheets 详情

- **前置依赖**：需安装 `uv`（`curl -LsSf https://astral.sh/uv/install.sh | sh`）
- **19 个工具**（读写单元格、批量更新、创建图表、搜索等）
- **Service Account 方式无需浏览器授权**，但需在 Drive 中手动共享文件夹给 SA 邮箱
- **设置**：Google Cloud Console → 启用 Sheets API + Drive API → 创建 Service Account → 下载 JSON
