# SciLens v1.3.8

面向 **Edge / Chrome Manifest V3** 的学术科研浏览器插件。纯本地离线查表（零会员费、无后端服务器、不限次数），内置 **23,037 本** SCI/SSCI/ESCI/AHCI 期刊数据（含 **近 5 年 2021–2025 IF 走势**、**JIF 百分位**、**Nature Index**、**综述 / Mega-Journal / Under Review 标记**）与 **153 刊** 独立 ISO 4 精准缩写规则（**150/153 核心刊支持离线缩写秒查与弹窗速查**）。

---

## 一、 核心功能（v1.3.8）

1. **10 大主流 SCI 检索平台全适配**（均支持直连及高校 WebVPN / EZproxy）：
   - **Google Scholar**（搜索页 + 学者主页）
   - **PubMed**、**Web of Science**、**ScienceDirect**、**Scopus**
   - **ACS Publications**（搜索页/目录页）、**Nature / Springer**、**Wiley Online Library**、**RSC Publishing**、**Semantic Scholar**
   - 统一精炼徽章（`IF` · `JCR Q1–Q4` · `中科院 2025 大类/Top` · `2025预警` · `已撤稿` · `自定义标签` · `[OA PDF]` · **`[i]` 详情卡片按钮**）+ **顶部排序/筛选栏**（在 React/Angular SPA 站点采用 CSS flex `order` 安全重排，不破坏框架 DOM）+ **`[译: 开/关]`** 标题与摘要双语翻译。
2. **任意 SCI 论文网页自动浮出 + 2D 持久化拖动**：
   - 4 级 DOI 识别（Meta → JSON-LD/DC/OG → URL → 标题区 DOI 链接，绝不误读参考文献区）。
   - **胶囊与详情卡片均支持上下左右 2D 自由拖动**，松手自动记住坐标，跨页面/重启 Edge 均保留上次位置，窗口缩放自动防出界（设置页可一键重置）。
3. **正文 + SI + Peer Review File 一键下载 & 自动重命名**：
   - 扫描 ACS / Nature / Springer / Elsevier (ScienceDirect) / Wiley / RSC / Cell / Science 等页面的**正文 PDF**、**SI 补充材料**（`.pdf`/`.docx`/`.doc`/`.xlsx`/`.zip`）与 **Peer Review File**，并在详情卡片异步补全后保持展开状态不重置。
   - 命名规则（对齐 ISO 4 文献归档规范）：
     - 正文：`{ISO4} {标题} {通讯作者们}.pdf`
     - SI：`{ISO4} {标题} {通讯作者们} SI.<原后缀>`（多文件自动编号 `SI1` / `SI2`）
     - 审稿文件：`{ISO4} {标题} {通讯作者们} Peer Review.<原后缀>`
   - 卡片 `Find PDF` 区提供**标题实时微调输入框**与 **`[英]` / `[中]`** 切换按钮，所见即所得预览保存名。
   - **原生下载自动接管（可在设置页开关）**：哪怕你在 ScienceDirect / Wiley 等页面手动点出版社自带的 PDF/SI/Peer Review 下载按钮，插件也会按当前标签页信息自动重命名。
   - **关于下载目录**：浏览器安全限制不允许扩展静默写任意绝对路径；关闭「每次下载强制弹出另存为」时会遵循 Edge 自身 `edge://settings/downloads` 的默认目录或「下载前询问我」设置，开启则会每次弹出文件夹选择框并预填好规范文件名。
4. **详情卡片（Shadow DOM 隔离，仿 OneScholar 紧凑布局）**：
   - `DOI`、`PMID`、`Type`、`Journal`、`Jabbr`（ISO 4）、`ISSN`、`Rank`（可点击 `▼` 展开中科院小类、JCR 学科排名、新锐小类、历史预警与撤稿详情）、`Publisher`、`Author`（**四级通讯作者加粗** + 绿色 ORCID `[iD]`）、`Year`、`Citation`（`GS / CR / OA / SS / PM`）、`Abstract`（支持一键 **`译 中文`**）、`Website`（含 **PubPeer**）、`Find PDF`。
   - 底栏：`Cite ▼`（默认 AIP 完整日期格式，可切 `GB/T 7714-2015` / `BibTeX` / `RIS`）、`文件名`、`DOI`、`☆` 自定义标签、`JSON`、`⚙`。

---

## 二、 在 Edge / Chrome 中安装与升级

### 首次安装
1. 前往 [Releases](https://github.com/CattleHerd6/SciLens/releases/latest) 下载 **`SciLens-Install-v1.3.8.zip`** 并解压到一个固定目录（解压后含 `extension/` 文件夹、`更新SciLens.bat` 与 `首次安装必读.txt`）。
2. 在浏览器地址栏打开 `edge://extensions` 或 `chrome://extensions`。
3. 打开 **“开发人员模式 / 开发者模式”** 开关。
4. 点击 **“加载解压缩的扩展 / 加载已解压的扩展程序”**，选择解压出来的 **`extension`** 文件夹即可。

### 从旧版升级到 v1.3.8
- 在扩展弹窗或设置页手动点击「检查更新」，双击 `更新SciLens.bat` 覆盖后点扩展页「重新加载」即可。
- v1.3.8 为安全与稳定性维护版：收紧后台消息来源校验与配置白名单，修复下载状态竞态/4xx 误触发/DOI 边界碰撞，改进摘要 Highlights 过滤、化学式与自由基排版、IF 走势图空值处理、SPA 状态清理、多年份 CSV 导入、更新脚本 CDN 复核与跨平台 ZIP 路径格式。

---

## 三、 内置数据版本与后续更新

- **中科院分区表**：`FQBJCR2025-UTF8.csv`（2025 升级版，官方已于 2026 年公告停更，永久内置）。
- **JCR 影响因子与分区**：`JCR2025-UTF8.csv`（2026 年 6 月最新）+ `JCR2021`–`JCR2024`（近 5 年 IF 历史趋势折线）。
- **新锐分区表**：`XR2026-UTF8.csv`（含 `Under Review` 风险标记）。
- **国际期刊预警名单**：`GJQKYJMD2025.csv`（现行 5 刊独立标红）+ `2020–2024` 历史名单（仅作备注，**不混用**）。
- **Nature Index**：内置自然指数核心期刊静态表（139 刊匹配入库）。
- **ISO 4 缩写规则**：独立维护于本仓库 `scripts/iso4_rules.json`（**153 刊** + **151 条 DOI 规则**，重建数据库零外部目录依赖）。
- 数据来源：开源仓库 `hitfyd/ShowJCR`。

### 每年 6 月如何更新新版 JCR？
- 点击插件 `⚙` 设置 → 第 7 项 **“导入新版 JCR CSV”**，选择 CSV 即可热更新（自动兼容 UTF-8 与 GBK、ShowJCR 多列格式及 Clarivate `2024 JIF` / `5-Year JIF` 表头）。

---

## 四、 版本变更记录

### v1.3.8（2026-12-30）
- **安全与权限收紧**：`TEST_TRANSLATE` 强制校验扩展特权页面来源，非特权 `SAVE_SETTINGS` 仅允许写入 `cardPos` / `capsulePos` / `gsTranslateEnabled` 白名单字段，杜绝页面脚本读取或篡改 API Key 及更新仓库配置。
- **下载链路与 DOI 边界修复**：修复原生下载早期 `interrupted` 竞态、超时未取消下载及 Stage 3 回退状态；仅在 `401`/`403`/`429`/`503`/网络错误时触发拦截回退，避免 404/410/500 死链打开验证标签；补强 DOI 与 `isUrlForeignArticle` 边界校验，避免前缀相同兄弟论文附件误重命名。
- **摘要、公式与界面稳定性**：改进 OpenAlex 扁平化要点与 Crossref XML Highlights 过滤、块级标签换行间隔、`pH < 5` 等不等式与自由基空格保留、IF 走势图空值跳过、SPA 节点回收/卸载清理、`OPEN_CARD_ON_PAGE` 切页竞态及 `customTags`/`useZhTitle` 实时同步。
- **数据导入、更新脚本与打包兼容**：多年份 JCR CSV 的 `multiCatCols` 改为选用最新年份分区与排名；`applyJcrOverrideToRecord` 保留 `jciQ` 并深拷贝 `c` 防止污染内存对象；`更新SciLens.bat` 在 `jsDelivr` 返回高于本地版本时仍继续复核权威源以防跳过版本，并收紧临时目录前缀判定、避免 `extension.bak` 占用触发误回滚；`release.mjs` 改用 `.NET ZipArchive` 生成 POSIX `/` 路径压缩包，兼容 Windows / macOS / Linux 解压。

### v1.3.7（2026-12-28）
- **Silverchair PDF 直下与重定向捕获**：针对 `pubs.rsc.org` 等启用 Cloudflare 防护的 Silverchair 站点，当后台 `fetch()` 遇到 `403` / 网络错误且目标为已知直链 PDF 端点时，自动依次尝试：① 经 `onDeterminingFilename` + `onChanged` 校验 MIME/状态的原生下载探测（遇 HTML 自动取消并清理）；② 后台静默标签捕获 302 跳转后的签名 CDN PDF 直链（`rscj.silverchair-cdn.com` / `watermark.silverchair.com` 等）后关闭标签并按规范重命名下载；③ 若仍停留在人机验证页，则直接切到该标签避免重复开窗。
- **Silverchair 解析与下划线 DOI 重命名**：`pdf_resolver.js` 新增 `watermark.silverchair.com`、`data-pdf-url`、`pdfLink`/`fileUrl` 支持；`service_worker.js` 支持将 CDN 路径中的下划线 DOI（如 `10.1039_c2ee02929d`）匹配回当前论文（`10.1039/c2ee02929d`）并正确接管重命名。

### v1.3.6（2026-12-25）
- **摘要提取修复**：排除 ScienceDirect `Highlights` / `Graphical abstract` 容器与 SPA JSON 中的 `author-highlights` / `Highlights` 节点（含仅包含 `<dl class="list">` 或 `<ul>` 要点列表且无正文段落的容器），保留化学自由基（如 `OH•`、`•OH`）安全判定；在 `service_worker.js` 中对 API/缓存摘要执行 Highlights 过滤与真实 DOM 摘要兜底优选。
- **HTML 实体解码**：在 `dom_detector.js` 与 `apis.js` 中补充统一 HTML 命名/数字实体解码（修复 `&nbsp;`、`&#160;` 等实体原样泄漏，兼容常见希腊字母与排版符号）。
- **IF 走势图修复**：修复 `card.js` `buildIfSparklineSvg` 中对象展开 `{ ...d, x, y }` 覆盖年份字段 `y` 导致横轴显示像素 Y 坐标的 Bug，恢复显示真实年份（如 `2021`–`2025`）。

### v1.3.5（2026-12-25）
- **卡片底栏与弹窗排版**：修复 `.sl-popover-slot` 占位导致右下角按钮偏左的问题；统一卡片右下角与弹窗右上角为等高圆角矢量 SVG 按钮；支持点击空白区域或按 `Esc` 优先关闭浮层；JSON 展开后高亮并自动滚到底部；卡片按 `top` 动态限制 `max-height` 防止拖动靠下时底栏出界。
- **交互与实时同步**：增加 `chrome.storage.onChanged` 实时同步设置（无需手动刷新）；胶囊态按需预翻中文下载标题；弹窗搜索框自动聚焦并支持点击复制刊名/ISSN；清理检索工具栏与信息按钮中残留的旧标识。
- **稳定性与下载**：修复检索栏点「重置」后残留「撤稿未核查」灰标；`Scholar` 增加单例 `MutationObserver` 与 `teardown`；同源下载超时覆盖流式响应体，超过 25 MB 的二进制附件嗅探头字节后直接转交后台原生下载。
- **更新链路与独立规则库**：修复 `jsDelivr` CDN 缓存延迟（返回不高于本地版本时自动向 `raw` / Releases API 复核）；`更新SciLens.bat` 增加临时目录运行拦截与 `Unblock-File`；安装包内附 `首次安装必读.txt`；独立迁入 **153 刊** ISO 4 规则至 `scripts/iso4_rules.json`（150/153 离线秒查），彻底解耦外部脚本依赖。

### v1.3.4（2026-12-23）
- **低调品牌与图标**：扩展名、弹窗、卡片顶栏统一为 `SciLens`，胶囊左标与图标重新生成为 `SL`，去掉显眼的 `LLY` 标识，改为设置页底部居中低调署名 `Made by LLY`。
- **开箱直连双语翻译**：新增国内直连的微软 Edge 免费翻译通道（`bing_free`），`auto` 模式按 **浏览器本地 → 微软 Edge → Google（超时收紧至 4.5s）→ 自定义大模型** 顺序自动切换；设置页新增「下载浏览器本地翻译包」按钮；卡片摘要翻译失败时保留可读中文错误提示与「重试 / 去设置」按钮。
- **ORCID 准确率提升**：新增 ISO 7064 MOD 11-2 校验与网页作者栏一手 ORCID DOM 提取；区分 OpenAlex `raw_orcid`（一手）与 `author.orcid`（同名消歧推测），禁止 Pass 2 姓+首字母复制 ORCID，并对同篇论文重复 ORCID 去重防串号；默认仅显示一手绿色 `iD`，设置页可按需开启灰标推测 `iD?`。

### v1.3.3（2026-12-23）
- **状态与构建安全**：`TOGGLE_JOURNAL_TAG` 改为 `mutateSettings` 整体串行化；`sessionWriteChain` 顺序化 `chrome.storage.session` 写入并在相关消息与标签事件前统一 `await ensureHydrated()`；设置页读取配置失败时锁定保存/导入/重置并提供重试按钮；CSV Parser 对未闭合引号抛出带行号错误，并分离 `JCI Quartile` 与 `JIF Quartile`；`build_db.mjs` 兼容 `-UTF8.csv` 预警文件名且在 `verifyDb` 通过后原子替换产物。
- **PDF 嗅探与下载回退**：HTML 判定移至 `%PDF-` 扫描之前，移除无魔数 `application/pdf` 兜底，拒绝纯文本错误页伪装、`data-download` 误判及 `main` 无关跟踪参数；Data URL（及 >25 MB）保存失败时保留 `blobUrl` 回退 `<a>` 下载；`OPEN_CARD_ON_PAGE` 如实传播失败状态。
- **摘要识别与 Rank 抽屉排版**：新增 `extractDomAbstract`，支持 Elsevier/ScienceDirect `.abstract.author` 等多出版社 DOM 摘要与 SPA JSON 回退；Rank 详情抽屉改为整行全宽布局、grid 对齐学科/排名、彩色分区小胶囊、Title Case 学科名、加宽 IF 折线图与右上角 `×` 关闭按钮。
- **性能、翻译与体验**：`searchJournalsLocal` 延后深拷贝至排序截断之后；`auto` 翻译复用已缓存 LLM 降级译文并增加 Google 短期失败冷却，超时覆盖响应体读取；`citations.js` 支持 `van der` / `von` / `de` 等粒子姓氏拆分；`main.js` 增加非学术页本地预检；`options.js` 改用 `TextDecoder('utf-8', { fatal: true })` 回退 GB18030，且与 `popup.js` 均改为先绑事件再异步加载；修复摘要翻译失败 toast 被 `renderCurrent()` 立刻清掉的问题。

### v1.3.2（2026-12-22）
- 补强 `pdf_resolver.js`、`dom_detector.js`、`db_matcher.js`、`citations.js`、`csv_parser.js` 与 `service_worker.js` 的跨站防污染、括号 DOI、多年份 JCR 覆盖、Conference Paper 引用格式、WebVPN 域名匹配与 Semantic Scholar 限流重试逻辑。

### v1.2.1（2026-12-22）
- **修复 ACS 新版 Silverchair 图表 PPT 幻灯片误判为 SI & 真实 SI 漏抓**：
  - 新增 `isFigureOrSlideUrl` 与 `isFigureOrSlideAnchor`，严格排除图表图片（`.png/.jpg/.tif` 等）、`DownloadImage.aspx` / `DownloadSlide` / `data-filetype="ppt"` / `/view-large/figure/` 以及 `<figure>`/`.fig`/`.graphical-abstract` 容器内链接；原生下载拦截亦跳过图片与幻灯片下载。
  - 移除过于宽泛的 `silverchair-cdn.com` 与 `DownloadFile` 匹配规则，拒绝 `?goto=supporting-info` 页内跳转链接与 `.aspx`/HTML 导航链接。
  - 精准适配 ACS Silverchair 真实 SI 结构（`.widget-ArticleDataSupplements` / `.dataSuppLink` / `a[data-doctype="dataSupplementDoc"]` / `/article-supplement/{id}/{ext}/...`），并支持从路径段识别 `.pdf`/`.docx`/`.xlsx` 等后缀。
  - 显式下载增加 `reconcileExtension`，根据服务端 MIME 或真实文件名自动校正扩展名，且遇到 `text/html` 登录/错误重定向时不强行改成 `.pdf`。
- **修复嵌套化学式下标空格 & ACS Silverchair 通讯作者识别**：
  - `collapseSubscriptHtml` 与 Crossref `stripHtml` 先解包 `<sub>`/`<sup>` 内嵌套的 `<em>`/`<i>` 标签（如 `TiO<sub><em>x</em></sub>` → `TiOx`），同时清洗 `citation_title` 内换行。
  - 新增 `.al-author-name` 专属通讯作者识别（依据 `.xref-corresp` / `.info-author-correspondence`），避免将机构名 `A∗STAR` 中的星号误判为通讯标记。

### v1.2（2026-12-21）
- **修复 ACS 新版 Silverchair 平台 SI 漏抓 & 假 `Peer Review (.pdf)` 误报**：
  - 新增 `isLikelyDownloadableUrl` 文件 URL 校验，过滤 `/transparent-peer-review`、`/page/policy/peer-review` 等 HTML 政策页（不再误判为 `.pdf`）。
  - 清洗 SI 说明文本中的 `"not peer-reviewed"` 免责声明，移除宽泛 `a[href*="peer-review"]` 选择器与 `div` 级父文本读取；只有真实文件链接或明确 `Peer Review File` 才归入审稿文件。
  - 新增 ACS Silverchair SI 选择器（`.supplementary-data`、`.data-supplement`、`a.data-supp-link`、`a[class*="DownloadFile"]`、`a[href*="_si_"]`、`silverchair-cdn.com`）与基于 **Supporting Information 标题的容器扫描**。
- **修复化学式下标空格**：`TiO <sub>x</sub>` / `CO <sub>2</sub>` 统一收紧为 `TiOx` / `CO2`（Crossref 标题解析与网页 `h1` 兜底同时生效）。
- **新增 9 大主流 SCI 检索平台适配（合计 10 大平台）**：PubMed、Web of Science、ScienceDirect、Scopus、ACS Publications（搜索/目录）、Nature / Springer、Wiley Online Library、RSC Publishing、Semantic Scholar（全部兼容高校 WebVPN/EZproxy，React/Angular SPA 站点使用 CSS flex `order` 安全排序）。

### v1.1

- **新增**：胶囊与卡片全屏 2D 自由拖动 + 本地持久化坐标 + 窗口缩放防出界 + 设置页一键重置位置。
  - 命名规则对齐 ISO 4 文献归档规范（自动加 `SI` / `Peer Review` 后缀）。
- **新增**：`downloads.onDeterminingFilename` 同步按标签页接管原站原生下载并重命名（带设置开关与文档后缀保护）。
- **新增**：Google Scholar 标题 & 摘要双语中文翻译（工具栏 **`[译: 开/关]`** 开关）、卡片摘要一键翻译、IndexedDB 译文缓存、Edge 原生 `Translator` → 免 Key Google 免费翻译 → 自定义 OpenAI 兼容大模型 API 三层方案。
- **修复**：后台异步补全回来时保留已展开的 `Rank` 抽屉、摘要区、JSON 预览和用户正在编辑的下载标题；延迟 2.6 秒自动复扫 SPA 动态加载的 SI / Peer Review 区块。

## 五、 手动检查更新与 GitHub 发布（`CattleHerd6/SciLens`）

### 下载文件说明（Releases 页面）
- **`SciLens-Install-v<版本号>.zip`**（首次安装推荐）：解压后包含 `extension/`、`更新SciLens.bat` 与 `首次安装必读.txt`。
- **`SciLens-v<版本号>.zip`**（更新包）：仅含 `extension/`，供 `更新SciLens.bat` 自动下载并覆盖更新使用。

### 使用者更新方法
- 插件**不会**后台自动联网检查或推送角标。需要查看新版时，点开弹窗右下角 **「检查更新」** 或设置页第 8 项 **「检查新版本」**。
- 若发现新版本，双击插件目录内的 **`更新SciLens.bat`**，脚本会自动从 GitHub / 国内镜像拉取新版压缩包、校验 `SHA-256` 并安全覆盖 `extension\`（原有标签、设置和 API Key 均保留）；完成后在 `edge://extensions` / `chrome://extensions` 点击 **「重新加载」** 即可。

### 维护者发版方法
1. 修改代码并同步提升 `extension/manifest.json` 与 `extension/shared/constants.js` 中的 `version`。
2. 运行一键打包脚本（自动跑测试、生成两个 zip 包并写入 `latest.json`）：
   ```powershell
   node scripts/release.mjs "本次更新说明"
   ```
3. 将 `latest.json`（及 `README.md`）上传/推送到 GitHub `CattleHerd6/SciLens` 的 `main` 分支，并在 **Releases → New release**（Tag 填 `v<版本号>`）同时上传 `release/SciLens-v<版本号>.zip` 与 `release/SciLens-Install-v<版本号>.zip` 后发布即可。

> **合规说明**：本插件仅聚合公开合法开放获取（OA）全文链接与用户在有权限页面（如高校 VPN）可直接访问的附件，不含 Sci-Hub / LibGen 等绕过付费墙功能。
