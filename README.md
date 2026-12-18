# Polar 3.4.9 官网 · GitHub Pages 部署说明

站点目录里只有三个文件，全部是 GitHub Pages 认的：

```
index.html    页面本体（单文件，无外部依赖）
CNAME         自定义域名：milkapp.cc.cd
.nojekyll     关掉 Jekyll，避免下划线文件被忽略
```

## 方式一：网页上传（最快，3 分钟）

1. 打开 https://github.com/new ，仓库名填 `polar-site`，选 **Public**，不要勾选任何初始化文件，点 Create repository。
2. 进入仓库 → **Add file → Upload files**，把 `index.html`、`CNAME`、`.nojekyll` 三个文件一起拖进去 → Commit changes。
   - `.nojekyll` 是隐藏文件，拖不进去也没关系，可以点 **Add file → Create new file**，文件名输入 `.nojekyll`，内容留空，提交即可。
3. 仓库 → **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 `main`，目录选 `/ (root)`，Save
4. 等 1～2 分钟，Pages 页面顶部会出现 `Your site is live at https://<用户名>.github.io/polar-site/`。
5. 在 Pages 的 **Custom domain** 里填 `milkapp.cc.cd`，点 Save（仓库里的 CNAME 文件会自动同步这一步）。
6. 去 DNS 面板加记录（见下一节）。等 DNS 生效后回到 Pages 勾选 **Enforce HTTPS**。

## 方式二：脚本上传（无需装 git）

本机已带 `deploy-pages.ps1`，只要拿到一个 GitHub Personal Access Token 就能一条命令建仓库、传文件、开 Pages：

```powershell
cd .\polar-site
.\deploy-pages.ps1 -User 你的用户名 -Token ghp_xxxxxx -Repo polar-site
```

Token 生成地址：https://github.com/settings/tokens （classic token，勾选 `repo` 与 `workflow` 即可；Fine-grained token 需要给该账号的 Repositories 读写权限）。

## 绑定 milkapp.cc.cd 的 DNS 设置

`milkapp.cc.cd` 当前在 DNSHE 的 NS（`a.ns.dnshe.org` / `b.ns.dnshe.org`）下解析，现在还没有 `milkapp` 这条记录，需要你在域名面板里自己加：

| 类型 | 主机记录 | 记录值 | TTL |
| --- | --- | --- | --- |
| CNAME | `milkapp`（有的面板要填 `milkapp.cc.cd`） | `<你的GitHub用户名>.github.io` | 600 或默认 |

要点：
- 必须是 **CNAME**，不要用 A 记录指向 GitHub 的 IP，自定义子域走 CNAME 才能正确签发证书。
- 记录值结尾**不要带斜杠、不要带仓库路径**，只写到 `xxx.github.io`。
- 保存后等 10 分钟～2 小时生效，可用 `nslookup milkapp.cc.cd 8.8.8.8` 检查。
- DNS 生效后再回 GitHub Pages 勾 **Enforce HTTPS**，证书通常是几分钟内自动签发。

## 常见问题

- **打开是 404**：Pages 还没构建完，或分支/目录选错（应为 `main` + `/ (root)`）。
- **证书一直签发失败**：先确认 CNAME 记录已经生效、且 CNAME 文件里的域名和 Pages 里填的完全一致；再在 Pages 里点一次 Save 触发重试。
- **国内访问慢或打不开**：GitHub Pages 在国内网络下不稳定，属正常现象。要稳定可加一层 Cloudflare（CNAME 指向你的 Pages 域名，开启代理），或把静态文件迁到国内对象存储 + CDN。
- **想换页面内容**：只改 `index.html` 后重新提交，Pages 会自动重新构建。
