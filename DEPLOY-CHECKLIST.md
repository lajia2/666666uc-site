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
| 待办 | GSC/Bing 验证、GA4 Measurement ID、IndexNow 首次推送、www 状态确认 |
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
| GA4 property | `G-37CSNW3FPB` | 新建，待填 |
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
