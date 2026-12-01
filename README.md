# C++ Primer 第 5 版 · 中文译注

《C++ Primer, Fifth Edition》（Lippman / Lajoie / Moo，Addison-Wesley，2013）第 1–19 章的中文译注，MkDocs + Material 静态站点，可直接发布到 GitHub Pages。

全书 **19 章、4 卷**，约 **37.6 万字**，附录术语表 **452 条**。

## 目录结构

```text
.
├── c1.md … c19.md          # 章节源文件（唯一的内容来源）
├── book.yml                # 卷与章的注册表（标题、卷属、源文件）
├── mkdocs.yml              # 站点配置（nav 由 build_site.py 写入标记区间）
├── data/glossary.tsv       # 全书术语表（en / zh / note / chapter）
├── scripts/build_site.py   # 由 cN.md 生成章节页 / 目录 / 术语表 / 导航 / 封面统计
├── docs/                   # MkDocs 源目录（章节页、目录、术语表由脚本生成）
├── overrides/              # Material 主题覆写
└── .github/workflows/deploy.yml   # GitHub Pages 自动构建发布
```

## 本地预览

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/build_site.py    # 生成 docs/ 下的章节页、目录、术语表
.venv/bin/mkdocs serve                    # http://127.0.0.1:8000/
```

只构建静态文件：

```bash
.venv/bin/python scripts/build_site.py
.venv/bin/mkdocs build --strict
```

## 发布到 GitHub Pages

1. 新建仓库，推送到 `main`；
2. 仓库 **Settings → Pages → Source** 选择 **GitHub Actions**；
3. 修改 `mkdocs.yml` 的 `site_url`（以及 `extra.repo`）为本仓库地址；
4. 推送后 `.github/workflows/deploy.yml` 会自动执行 `build_site.py` 与 `mkdocs build --strict` 并发布。

```bash
git init
git add .
git commit -m "C++ Primer 第 5 版中文译注"
git branch -M main
git remote add origin git@github.com:<你的账号>/<仓库名>.git
git push -u origin main
```

## 体例

- 只译正文：不译各节习题与 Defined Terms，术语集中收录在附录[术语表](docs/glossary.md)；
- 术语首次出现写作「**中文（English）**」，其后只用中文；
- 代码字符不改、只译注释；程序输出用纯文本块保留；
- 每章有「本章导读」「章首」与「本章小结」；
- 原书的 KEY CONCEPT / TIP / WARNING 框分别对应 `!!! quote` / `!!! tip` / `!!! warning`，译者补充用 `!!! note`。

## 说明

- 收录范围为原书第 1–19 章正文，附录 A（The Library）与索引未收录。
- 原书 PDF 仅作本地抽取素材，已在 `.gitignore` 中排除，不会进入仓库。
- 译文仅供学习交流，原书版权归 Stanley B. Lippman、Josée Lajoie、Barbara E. Moo 与 Addison-Wesley 所有，请勿用于商业用途。
