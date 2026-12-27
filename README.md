# 夏娜拦截 · 官网（GitHub Pages）

域名：**拦截.cn** → punycode **`xn--mou4p.cn`**（已写进 `CNAME`）

## 目录

```
index.html        首页（介绍 + 规则说明 + 下载）
style.css         样式
assets/           icon.png / shana_idle.gif / shana_avatar.png
downloads/        APK、debug APK、源码 zip、patch、说明 md
CNAME             GitHub Pages 自定义域名（xn--mou4p.cn）
.nojekyll         关掉 Jekyll 处理
```

## 上线步骤（GitHub Pages）

### 1. 建仓库、传文件

- GitHub 新建一个 **public** 仓库，比如 `shana-site`
- 把本目录里所有文件传到仓库根（网页上传 / GitHub Desktop / git 都行）

用命令行的话：

```sh
cd shana-site
git init
git add .
git commit -m "夏娜拦截 官网"
git branch -M main
git remote add origin https://github.com/<你的用户名>/shana-site.git
git push -u origin main
```

> 文件大小：GitHub 单文件上限 100MB，我们的 APK 是 53MB / 73MB，能传
> （超过 50MB 会提示 warning，不影响）。嫌大可以只传正式版 APK。

### 2. 开 Pages

仓库 → **Settings → Pages** → Source：`Deploy from a branch` → Branch：`main` → 目录 `/ (root)` → Save。

等 1 分钟，得到 `https://<你的用户名>.github.io/shana-site/`。

### 3. 绑自定义域名

- Settings → Pages → **Custom domain**：填 `拦截.cn`（若不允许中文，就填 `xn--mou4p.cn`）→ Save
- 仓库里已经有 `CNAME` 文件（内容是 `xn--mou4p.cn`），一般会自动识别
- 保存后勾上 **Enforce HTTPS**（证书由 GitHub 自动签，等几分钟）

### 4. DNS 记录（域名商后台）

| 类型 | 主机 | 值 |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `<你的用户名>.github.io` |

（IPv6 可选加：`2606:50c0:8000::153`、`2606:50c0:8001::153`、`2606:50c0:8002::153`、`2606:50c0:8003::153`）

> 域名商后台里主机记录可以直接打「拦截.cn」；DNS 实际存的是 `xn--mou4p.cn`。

### 5. 完成

访问 `https://拦截.cn` 就能看到首页；下载链接都是相对路径，不用改。

## 注意

- GitHub Pages 是静态站，不能跑后端；够用。
- 国内访问偶尔慢/掉，属正常。
- 换下载文件：替换 `downloads/` 下同名文件，push 就更新。
- 换域名：改 `CNAME` 文件内容，并在 Settings → Pages 里重新填。
