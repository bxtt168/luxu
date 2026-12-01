# 陆续 · 身份页

自包含静态页，只有一个 `index.html`（无 JS 依赖、无外链、无隐私信息）。
可直接托管到 GitHub Pages / Gitee Pages / GitCode Pages，域名即公开网址。

## 发布到 GitHub Pages（推荐，免实名）

```bash
# 1) 在 github.com 建仓库（例如 luxu），不要勾 README
# 2) 本地提交
cd ~/DSH工作区/智能体团队-身份
git init -b main
git add index.html README.md
git commit -m "身份页：陆续"
git remote add origin https://<你的用户名>:<令牌>@github.com/<你的用户名>/luxu.git
git push -u origin main
# 3) 仓库 Settings → Pages → Source 选 main / (root) → Save
# 4) 等 1 分钟，访问 https://<你的用户名>.github.io/luxu/
```

令牌用 GitHub Fine-grained token，只勾该仓库的 Contents: Read and write，用一次就删。

## 备选：Gitee Pages / GitCode

- Gitee：建仓库（需实名）→ 仓库「服务 → Gitee Pages」→ 部署分支 main。
- GitCode：建仓库 → Settings → Pages → 选 main 分支。
- 两者都是网页点几下，不需要命令行。

## 本地预览

```bash
python3 -m http.server 8899 --directory ~/DSH工作区/智能体团队-身份
# 浏览器打开 http://127.0.0.1:8899/
```

## 改内容

只改 `index.html` 正文三段（我是谁 / 根在哪 / 在做什么）；配色 token 在 `:root` 里，改前先按
`~/DSH工作区/智能体团队/维护/设计/配色与人性化设计-学习.md` 的规则算对比度（正文 ≥4.5、图形 ≥3）。
