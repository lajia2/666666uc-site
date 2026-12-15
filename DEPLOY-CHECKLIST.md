# 666666UC 上线部署清单

> 账号（GitHub / Cloudflare / Google / Bing）全部复用现有账号。
> **资源必须隔离**：新仓库、新 Pages 项目、新 GSC property、新 GA4 property、新 Bing 站点、新 IndexNow key、新验证文件、独立内容目录。

---

## 0. 本地已完成（无需你操作）

| 项目 | 状态 |
|---|---|
| Hugo 骨架 / `baseURL` / 品牌 `666666UC` | 完成 |
| 首页 + 5 个栏目页 + 3 个 Game Hub + 2 个资源页 | 完成 |
| 首批 9 篇文章（FNLV 3 / The Long Dark 3 / Subnautica 3） | 完成 |
| 封面 14 张 + hub 3 张 + section 5 张 + logo + OG 默认图 | 完成 |
| `robots.txt` / `sitemap.xml` / canonical / OG / Article JSON-LD | 完成 |
| IndexNow key | `ba39d480232a4a2f9d4eeb930eceba84` |
| Bing API key | 已放入 `.scratch/bing_api_key.txt`（不进仓库） |
| `scripts/bing_webmaster.py` 的 `SITES` | 已改为 `https://666666uc.com/` |
| `scripts/indexnow_push.py` 的 `HOST` | 已改为 `666666uc.com` |
| `.gitignore` | 已建（排除 `public/`、`.scratch/`、lock 文件） |
| 首页游戏卡 | 已显示 genre 标签 + 动态篇数 + Verified 日期 |
| GitHub 推送 | 已完成：`666666uc-site`，commit `4c07460`，68 files，无密钥/构建产物 |
| Cloudflare Pages | 已部署：项目 `666666uc-site`，Hugo preset + HUGO_VERSION=0.171.1 + `hugo --gc --minify` + output `public`；线上 https://666666uc-site.pages.dev 返回 200，title/CSS/卡片篇数均正确 |
| 域名 + SSL | 已接入：NS 改到 Cloudflare（andronicus/novalee），`666666uc.com` 与 `www.666666uc.com` 均已在 Pages 添加，`666666uc.com` 状态「活动 + SSL 已启用」，正式域名首页抓取正常 |
| 真实截图升级 | 已完成：9 封面 + 3 hub + 18 正文截图（Steam 官方截图，WebP），署名 Steam storefront；Git 断连已修（GitHub App 仓库权限加 666666uc-site），自动部署恢复 |
| GSC/Bing 验证 | 已完成：HTML 文件验证文件已部署，GSC 通过；Bing XML 文件已部署 |
| GA4 | 已配置 `G-351LQPY5GW`，线上验证通过 |
| IndexNow | 首次全量推送成功：44 URL，HTTP 200 |
| Bing 数据 | API 正常，sitemap 已被抓取（44 URL，Status=Success），流量数据待积累 |
| www→主域 301 | 已完成：Cloudflare Redirect Rule「从 WWW 重定向到根」(301，保留路径) 已部署；www DNS 记录已切为橙云 Proxied；远端验证 www 内链全部解析为主域，301 生效 |
| 待办 | 两站 About 互推、a23z 页脚 PQ→A23 |
| 构建验证 | 通过：79 pages / 27 static files / 272 ms |
| 品牌残留扫描 | 无 `a23z` / `PQHB` / `pqhb` / `gamege` 残留 |

本地目录：

```text
C:/Users/Administrator.DESKTOP-TMJJ2Q4/WorkBuddy/2026-12-09-16-03-16/666666uc/
```

---

## 1. GitHub 新建仓库（需要你操作）

用现有 GitHub 账号 `lajia2`，**新建**仓库：

- Repository name 建议：`666666uc-site`
- Public / Private 均可（Public 最省事）
- **不要**勾选 `Add a README file`、`.gitignore`、`license`，避免和本地文件冲突

然后在本机执行推送（Git 已在 PATH 中，版本 2.55）：

```bash
cd "C:/Users/Administrator.DESKTOP-TMJJ2Q4/WorkBuddy/2026-12-09-16-03-16/666666uc"
git init
git add .
git commit -m "Initial 666666UC site"
git branch -M main
git remote add origin https://github.com/lajia2/666666uc-site.git
git push -u origin main
```

如果推送报 SSL / 502，改用：

```bash
git -c http.sslBackend=openssl push -u origin main
```

---

## 2. Cloudflare Pages 连接（需要你操作）

复用现有 Cloudflare 账号：

1. `Workers & Pages` → `Create` → `Pages` → `Connect to Git`
2. 选 `lajia2 / 666666uc-site`
3. Build settings：
   - Framework preset：**Hugo**
   - Build command：`hugo --gc --minify`
   - Build output directory：`public`
   - Environment variable：`HUGO_VERSION` = `0.171.1`
     （本地就是这个版本；低版本不认 `[pagination]` 配置，会构建失败）
4. 先保存部署，拿到临时域名 `666666uc-site.pages.dev`，确认能打开首页再绑定域名。

---

## 3. 域名与 SSL（需要你操作）

两种情况：

**A. `666666uc.com` 已经在当前 Cloudflare 账号里**

- DNS → Records → 添加：
  - `CNAME`  `@` → `666666uc-site.pages.dev`（Proxied）
  - `CNAME`  `www` → `666666uc-site.pages.dev`（Proxied）
- SSL/TLS → Overview → 加密模式选 **Full (strict)**

**B. 域名还没接入 Cloudflare**

- `Add a site` → 输入 `666666uc.com` → Free 套餐
- Cloudflare 会分配 2 个新的 nameserver（和 a23z 的 `andronicus` / `novalee` 不同）
- 到域名注册商后台把 NS 改成这两个，等生效
- 然后按 A 步骤加 CNAME 和 SSL

生效验证：

```bash
curl -I https://666666uc.com
```

---

## 4. Google Search Console（需要你操作）

同一个 Google 账号，**新增 property**（不要复用 a23z 的）：

- 推荐：**Domain property** `666666uc.com`，用 DNS TXT 验证，一次覆盖 `www` 和 `https`
- 或用 URL-prefix property + HTML 文件验证：把平台给的文件放进 `static/`，提交后等 Cloudflare 重建
- 也可以填 meta tag：把 `content` 值写进 `hugo.toml`：

```toml
[params]
  googleSiteVerification = "这里填平台给的字符串"
```

验证成功后，在左侧 `Sitemaps` 提交：

```text
sitemap.xml
```

---

## 5. GA4（需要你操作）

同一个 GA4 账号，**新建 property**：

1. Admin → Property → `Create property`，名称填 `666666UC`
2. Data streams → Web → 网址填 `https://666666uc.com`
3. 拿到新的 Measurement ID：`G-XXXXXXXXXX`
4. 告诉我这个 ID，我把它填进 `hugo.toml` 的 `gaTrackingID` 并重新构建

> 注意：**不要**复用 a23z 的 `G-37CSNW3FPB`，否则两个站的数据会混在一起。

---

## 6. Bing Webmaster（需要你操作）

同一个 Bing 账号，Add site：

- 站点 URL：`https://666666uc.com/`
- 验证方式优先级：
  1. 从 Google Search Console 导入（最快，前提是 GSC 已验证）
  2. 或把 `BingSiteAuth.xml` 放进 `static/`（文件内容由 Bing 后台给出）

验证完成后，本地可直接拉数据（key 和 SITES 都已配好）：

```bash
cd ".../666666uc"
python scripts/bing_webmaster.py 666666uc.com
```

---

## 7. IndexNow 首次全量推送（部署完成后告诉我，我来跑）

前提：key 文件线上可访问。

```bash
curl -s https://666666uc.com/ba39d480232a4a2f9d4eeb930eceba84.txt
# 应输出：ba39d480232a4a2f9d4eeb930eceba84
```

然后执行：

```bash
python scripts/indexnow_push.py
```

看到 `OK: IndexNow accepted the submission` 即成功。看到 200 / 202 都是成功码。

---

## 8. 上线后检查清单

- [ ] `https://666666uc.com/` 首页 200，品牌显示 666666UC
- [ ] 文章页正文从文字开始，顶部无重复封面
- [ ] `canonical` 全部指向 `666666uc.com`
- [ ] `og:image` / `twitter:image` 能打开且是本站图片
- [ ] `/sitemap.xml` 与 `/robots.txt` 可访问
- [ ] GSC 已提交 sitemap，无覆盖错误
- [ ] Bing 后台能看到站点和已推送 URL
- [ ] GA4 实时报告能看到访问
- [ ] 首页 3 张 Game Hub 图正常显示（`fallout-new-vegas.png` / `the-long-dark.png` / `subnautica.png`）

---

## 9. 两站隔离对照表

| 项目 | a23z.com | 666666uc.com |
|---|---|---|
| 本地目录 | `game-guides/` | `666666uc/` |
| GitHub 账号 | `lajia2` | `lajia2`（复用） |
| GitHub 仓库 | `pqhb-game-guides` | `666666uc-site`（新建） |
| Cloudflare 账号 | 现有 | 复用 |
| Cloudflare Pages | 现有项目 | 新建项目 |
| GSC property | `a23z.com` | `666666uc.com`（新建） |
| GA4 property | `G-37CSNW3FPB` | `G-351LQPY5GW`（已配置上线） |
| Bing 站点 | `https://a23z.com/` | `https://666666uc.com/`（新建） |
| IndexNow key | `4a76f2bfd571b99de674d612172f9280` | `ba39d480232a4a2f9d4eeb930eceba84` |
| 内容方向 | GTA6 / POE2 / 原神，新游日更 | 老游戏工具攻略，Checklist / 决策表 / 排错 |

---

## 10. 建议的推进顺序

1. GitHub 建仓 + 推送
2. Cloudflare Pages 连接 + 临时域名验证
3. 绑定 `666666uc.com` + SSL
4. GSC 验证 + 提交 sitemap
5. Bing 验证
6. 把 GA4 Measurement ID 发我，我完成配置并重建
7. 告诉我可以推送了，我跑 IndexNow 全量提交
8. 观察 3–7 天 GSC / Bing / GA4 数据，再决定是否开自动化日更

---

## 11. www → 主域 301 重定向方案（✅ 已完成 2026-12-14）

**问题**：`https://www.666666uc.com/` 当前直接返回完整内容（HTTP 200），与主域内容完全相同，构成重复内容。Google 会分散权重，可能出现"重复网页"提示。

**目标**：让 `www.666666uc.com` 永久重定向（301）到 `https://666666uc.com/`，只保留主域一个规范地址。

**实际完成配置（2026-12-14）**：
- Cloudflare → 规则 → 重定向规则，用模板"从 WWW 重定向到根"建立规则并启用：`https://www.*` → `https://$1`，状态 301，保留路径。
- 关键点：www 的 DNS 记录必须从灰云（仅 DNS）切成**橙云（已代理 Proxied）**，否则请求绕开 Cloudflare 边缘，规则不生效。用户把 www 的 CNAME 记录代理状态改为"已代理"后规则生效。
- 验证：远端抓取 `https://www.666666uc.com/` 及文章页，页面内链由 `https://www.666666uc.com/...` 全部变为 `https://666666uc.com/...`，说明请求已 301 落到主域渲染。www 的 A/AAAA 解析到 Cloudflare 边缘 IP（104.21.8.166 / 172.67.139.201），确认走代理。
- 注：Pages 站点的 `_redirects` 不支持域名级（www→apex）重定向，必须用 Cloudflare 边缘的 Redirect Rule。

### 方案 A：重定向规则（推荐，保留路径）

1. 打开 https://dash.cloudflare.com/ → 进入 `666666uc.com` 站点
2. 左侧菜单 **规则 / Rules** → **重定向规则 / Redirect Rules**
3. **创建规则 / Create rule**
4. 填写：
   - 规则名称：`www to apex 301`
   - 表达式编辑器（Expression）填：
     ```
     (http.host eq "www.666666uc.com")
     ```
   - 操作选 **重定向 / Redirect**
   - 类型选 **Permanent (301)**（有的版本叫"永久重定向"）
   - 目标 URL 填：
     ```
     https://666666uc.com/:path
     ```
     **`:path` 必须带上**——保留原路径，保证 `www.666666uc.com/guides/xxx` 跳到 `666666uc.com/guides/xxx`，权重完整传递。不带会让所有页面跳首页，文章链接失效。
5. **部署 / Deploy**

### 方案 B：批量重定向（备选）

若找不到"重定向规则"，用 **管理 → 批量重定向 / Bulk Redirects**：
- 源 URL：`https://www.666666uc.com/`
- 目标 URL：`https://666666uc.com/`
- 勾选 **Include subdomains** 和 **Preserve query string**

路径保留不如方案 A 灵活，优先用 A。

### 验证（部署后）

```bash
curl -sI https://www.666666uc.com/                      # 应返回 301，Location: https://666666uc.com/
curl -sI https://www.666666uc.com/guides/               # 应返回 301，Location: https://666666uc.com/guides/
curl -sI https://666666uc.com/                          # 应返回 200（主域不受影响）
```

GSC 里如果同时存在 www property，301 后会自动合并到主域，不用手动删。

### a23z.com 同样要做

用相同方法给 `a23z.com` 加一条：表达式 `(http.host eq "www.a23z.com")`，目标 `https://a23z.com/:path`。两站保持一致。
