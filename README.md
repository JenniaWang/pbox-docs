# P-Box · GitHub Pages 文档站点

本目录托管 P-Box 应用的**隐私政策**与**用户服务协议**静态站点，供 App Store 审核与全球用户访问。

## 📄 页面清单

| 文件 | 用途 | 默认语言 |
|------|------|---------|
| `index.html` | 站点首页（中文） | 中文 |
| `index_en.html` | 站点首页（英文） | English |
| `privacy_policy.html` | 隐私政策（中文） | 中文 |
| `privacy_policy_en.html` | Privacy Policy (English) | English |
| `user_agreement.html` | 用户服务协议（中文） | 中文 |
| `user_agreement_en.html` | User Service Agreement (English) | English |
| `assets/styles.css` | 全站样式 | — |
| `assets/favicon.svg` | 站点图标 | — |

## 🌐 访问地址

部署成功后默认 URL 格式：

```
https://<your-github-username>.github.io/P-Box/
```

或在 `Settings → Pages` 配置自定义域名后：

```
https://docs.pbox.app/      （示例，需先购买并绑定域名）
```

具体页面 URL：

| 页面 | URL |
|------|-----|
| 首页（中文） | `https://<host>/index.html` |
| 首页（英文） | `https://<host>/index_en.html` |
| 隐私政策（中文） | `https://<host>/privacy_policy.html` |
| 隐私政策（英文） | `https://<host>/privacy_policy_en.html` |
| 用户协议（中文） | `https://<host>/user_agreement.html` |
| 用户协议（英文） | `https://<host>/user_agreement_en.html` |

## 🚀 部署方法

### 一次性配置（GitHub 端）

1. 进入 GitHub 仓库 → **Settings** → **Pages**
2. **Source**：选择 `GitHub Actions`（不要选 `Deploy from a branch`）
3. （可选）**Custom domain**：填入你的域名（如 `docs.pbox.app`），并在你的 DNS 提供商添加 CNAME 记录指向 `<username>.github.io.`
4. （可选）勾选 **Enforce HTTPS**

### 自动部署

工作流文件位于 `.github/workflows/pages.yml`，触发条件：

- 推送到 `master` 分支且 `docs/` 目录有变更
- 或在 GitHub Actions 页面手动点击 **Run workflow**

部署完成后，访问地址会显示在 Actions 运行结果的页面底部。

## ✏️ 更新文档

### 方式一：直接编辑 HTML（推荐用于站点）

直接编辑 `docs/` 下的 HTML 文件后提交。每次推送到 `master` 会自动部署。

### 方式二：与 Markdown 源文件同步（推荐用于源文档管理）

源文档位于 `Documents/legal/`：

- `Documents/legal/PRIVACY_POLICY.md` / `PRIVACY_POLICY_en.md`
- `Documents/legal/USER_AGREEMENT.md` / `USER_AGREEMENT_en.md`

每次更新 Markdown 后，需要手动将内容同步到 `docs/*.html`（或后续可配置自动转换工具）。

## 🧪 本地预览

启动一个简易 HTTP 服务器即可预览：

```bash
cd docs
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```

或使用 macOS 自带的 PHP：

```bash
cd docs
php -S localhost:8000
```

或使用 Node.js：

```bash
cd docs
npx http-server -p 8000
```

## ⚠️ 注意事项

1. **不要提交 `CNAME` 文件以外的 GitHub Pages 内部文件到 `docs/`**（如 `_config.yml` 等），本站点使用纯静态 HTML，不依赖 Jekyll 等构建工具。
2. **每次更新文档后**，务必刷新浏览器缓存（Cmd + Shift + R）查看最新版本。
3. **隐私政策/用户协议必须与 App 实际功能一致**。修改 App 功能后请同步更新对应文档。
4. **国际化语言切换**：中英文页面通过顶部右上角的语言按钮切换，URL 路径完全独立。

## 📞 联系

如有问题，请联系 P-Box 团队：

- 应用内反馈：设置 → 关于 → 联系我们
- 邮箱：jenniawang@outlook.com