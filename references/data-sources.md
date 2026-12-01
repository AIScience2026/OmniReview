# 数据源与脚本用法

## 主干三库

### 1. OpenAlex — 首选，覆盖最广

⚠️ **2026 年计费新规（实测 2026-12-01）**：OpenAlex 已从「完全免费」改为**按请求计费**——
无 key 时与同 IP 所有用户共享 **$0.10/天**免费预算（每次检索约 $0.001，约 100 次/天），**429 高发**；
免费 key 自享 **$1/天**。

**注册（1 分钟，key 归用户所有）**：`POST https://api.openalex.org/api-keys` 传
`{"email": "<你的邮箱>"}` → 邮件点击激活。未激活的 key 返回 403（key_not_activated）。
**key 通过环境变量 `OPENALEX_API_KEY` 传入（Windows 支持注册表 HKCU\Environment 兜底），
脚本自动探测；无 key 时打印注册引导并继续走共享额度，不硬失败。**
官方明确支持「用户自带 key」（BYOK）：每个用户用自己的 key 花自己的额度，可随时在
openalex.org 撤销。**skill 发布包绝不内置任何 key**（见下文「分发模式」）。

- 端点：`https://api.openalex.org/works?search={query}&per-page=100&mailto={email}`
- 鉴权：`api_key=KEY` query 参数（脚本已实现）或 `Authorization: Bearer` 头
- 过滤：`filter=from_publication_date:2015-01-01,type:article`
- 摘要以倒排索引返回（`abstract_inverted_index`），脚本已实现重建
- 附加 polite pool（mailto 参数）即获更高速率（约 10 req/s）
- `open_access.oa_url` 直接给出 OA 全文链接（download.py 的兜底数据源）
- 实测（2026-12-01）：`--terms "robot|trust"` 命中 3 条（库内 8,851 条），无 key 共享额度下成功

### 2. Semantic Scholar — 引文与 TLDR 好
- 端点：`https://api.semanticscholar.org/graph/v1/paper/search?query={q}&fields=externalIds,title,authors,year,venue,publicationTypes,citationCount,abstract,openAccessPdf&limit=100`
- 免费共享池限流严重（实测常 429）：脚本已内置退避重试，**持续 429 时优雅降级为空结果**（不阻塞流程，但须在 文献检索报告.md 记录该库失败）
- **API key（推荐）**：脚本自动探测 `SEMANTIC_SCHOLAR_API_KEY` / `S2_API_KEY` / `semantic_api_key` 环境变量或 Windows 注册表（HKCU\Environment 兜底），以 `x-api-key` 头发送；有 key 时间隔降为 1.1s（官方 1 req/s 限制）
- **S2 状态码诊断**（实测 2026-09-06）：429 = 限流（等待重试即可）；**403 Forbidden = key 被全局拒绝**（search 与 paper 详情端点均拒）——原因通常是 key 未激活（部分申请需按邮件确认）、已被吊销、或 key 实际属于其他服务。403 时不应重试，直接降级跳过并提示用户核对 key 来源邮件
- `externalIds.DOI` 用于合并去重；`openAccessPdf.url` 为 OA 链接

### 3. Crossref — DOI 元数据权威
- 端点：`https://api.crossref.org/works?query={q}&rows=100&mailto={email}`
- 摘要仅部分出版商提供（JATS XML，脚本做标签剥离）；subject/type 字段完整
- 适合做 DOI 校验与元数据补全
- **数量参数已统一为 `--limit`**（与另三库一致）；`--limit 0` = 取全部匹配，脚本内部 `rows` 分页至 `total-results` 或 `MAX_SAFE=10000` 上限，并打印 `total_available`

## 补充源：DeepXiv（智源研究院开源）
- 安装（隔离 venv）：`pip install deepxiv-sdk`；CLI `deepxiv`，SDK `from deepxiv_sdk import Reader`
- **令牌必须手动注册**（安装不会自动注册）：https://data.rag.ac.cn/register 免费，1000 请求/天
- 令牌配置三选一（脚本 `search_deepxiv.py` 自动探测）：环境变量 `DEEPXIV_TOKEN` / 当前目录 `.env` / 家目录 `~/.env` 写一行 `DEEPXIV_TOKEN=xxx`。**完整分步指引（注册→配置→验证→安全）见 `deepxiv-setup.md`**
- 覆盖：arXiv 全量 T+1 + PMC，混合检索（BM25+向量），每日增量更新
- 用途一（补充检索，脚本化）：`python search_deepxiv.py --query "..." --since 2023 --limit 100 --out _working/search/deepxiv_q1.csv`；无令牌时脚本 exit 2 并给出注册指引，不阻塞其他库
- 用途二（Tier 2 精读层，无 PDF 依赖）：
  - `deepxiv paper {arxiv_id} --brief`（标题/TLDR/关键词/引用数，token 极低）
  - `deepxiv paper {arxiv_id} --head`（章节分布）
  - `deepxiv paper {arxiv_id} --section "Methods"`（定点精读）
  - 免鉴权测试论文：2409.05591、2504.21776（可用于验证阅读链路）
- 限制：人文社科覆盖弱（arXiv 为主）；令牌耗尽时记录并跳过；DOI 统一映射为 `10.48550/arXiv.{id}` 以便与三库去重合并
- 实测（2026-12-01）：SDK 已安装，`--query "robot trust"` 命中 3 条；Tier 2 精读层用官方测试论文 2409.05591 验证通过（brief 模式返回标题/TLDR/关键词/引用数）

## Tier 2 下载调度链（download.py）

按优先级自动降级，全部可选：

1. **scansci-pdf**（若 `shutil.which("scansci-pdf")`）：最强——20+ 源竞速、WebVPN/CARSI 付费墙、批量队列。调用：`scansci-pdf get {doi}`
2. **auto-paper-harvester**（若已安装）：出版商 TDM API（Wiley/Elsevier/Springer）→ OA 回退 → Playwright 机构 cookie 兜底
3. **内置兜底**：OpenAlex `oa_url` → Unpaywall API（`https://api.unpaywall.org/v2/{doi}?email={email}`）→ arXiv DOI 直映（10.48550/arXiv.*）

⚠️ **邮箱要求（2026-12-01 实测）**：Unpaywall **拒绝 example.com 类占位邮箱**（HTTP 422
「Please use your own email address」）。`download.py` 的邮箱解析顺序：
`--email` 参数 → 环境变量 `OMNIREVIEW_EMAIL` → **都没有则报错退出（exit 2）**，
不会静默用占位邮箱导致 OA 兜底无声失效。

PDF 命名：`{第一作者姓}_{年份}_{标题前6词缩略}_{DOI尾段}.pdf`。失败论文输出 `pdfs/unavailable.csv`（含元数据），供人工走机构馆际互借（ILL）。

## 通用注意

- 所有请求必须带 `mailto` / `User-Agent`（polite pool 礼仪）
- 检索式逐字留档到项目根目录 `文献检索报告.md`（PRISMA 第 7 条证据）
- 单库失败不阻塞：记录失败原因后继续，报告中披露覆盖范围

## API key 分发模式（skill 打包红线）

**底线：skill 发布包（zip / GitHub 仓库 / WorkBuddy 包）绝不内置任何 API key。**

各源当前采用的模式：

| 源 | 模式 | 说明 |
|---|---|---|
| OpenAlex | **模式 A：注册引导（BYOK）** | 脚本探测 `OPENALEX_API_KEY`（环境变量 / Windows 注册表），无 key 时打印注册引导（1 分钟），继续走 IP 共享 $0.10/天，**不硬失败**。官方明确允许「用户自带 key」：每个用户用自己的 key 花自己的 $1/天额度，可随时撤销——与 skill 分发模式天然兼容 |
| Semantic Scholar | 同上（BYOK） | `SEMANTIC_SCHOLAR_API_KEY` 等环境变量 / 注册表；无 key 走免费共享池（429 退避） |
| DeepXiv | 同上（BYOK） | `DEEPXIV_TOKEN`，注册 https://data.rag.ac.cn/register |
| Unpaywall | 无 key，用真实邮箱 | `--email` / `OMNIREVIEW_EMAIL`，必填（见上） |

**为什么不能内置 key**：① 打包即泄露，任何下载 skill 的人都能提取；② 所有人共享同一个
$1/天额度，一个用户就把全体的量烧光；③ 违反 OpenAlex「key 只能用于本人请求」的规则。

**Pro 版升级路径（OpenAlex 官方文档确认，2026-12-01）**：
- OpenAlex **不支持 client_id 自注册**（key 一律绑定个人/组织邮箱账号）
- Pro 版若要「用户免注册、平台承担算力」，官方模式是：**app 自己的 key + prepaid usage
  预付费**（免费 $1/天用完后自动走预付余额），或年付计划（组织 key：Member $20/天、
  Member+ $100/天、Partner $200+/天）；官方明确「向自己的用户收费是允许的（数据 CC0）」
- 注意「One app, one key」规则：免费 key 驱动的同一 app 的所有用户共享一个免费日，
  不可注册多个免费账号轮换规避
