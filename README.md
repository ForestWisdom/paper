# Paper

基于 MkDocs + Material 主题的个人论文阅读笔记网站。

## 特性

- 📚 按研究领域分类整理
- 🔍 内置搜索，支持中英文
- 🎨 Material 主题，支持亮色/暗色模式
- 🚀 GitHub Actions 自动部署到 GitHub Pages
- ✍️ 纯 Markdown 编写，简洁易维护
- 📱 移动端友好

## 在线访问

`https://forestwisdom.github.io/paper/`

## 本地开发

### 环境要求

- Python 3.7+
- pip

### 安装依赖

```bash
cd paper
pip install -r requirements.txt
```

### 本地预览

```bash
mkdocs serve
```

浏览器访问 `http://127.0.0.1:8000`，文件修改后自动刷新。

## 使用指南

### 添加论文笔记

1. 在 `docs/` 下创建分类目录，如 `docs/llm/`
2. 创建 Markdown 文件，使用以下模板：

```markdown
# 论文标题

<div class="paper-meta" markdown>
**作者**:
**机构**:
**会议/期刊**:
**论文链接**:
</div>

<div class="paper-tags" markdown>
<span class="paper-tag">标签1</span>
<span class="paper-tag">标签2</span>
</div>

## 📝 摘要

## 💡 核心思想

## 📊 实验结果

## 🤔 个人笔记
```

3. 在 `mkdocs.yml` 的 `nav` 中添加导航：

```yaml
nav:
  - Home: index.md
  - LLM:
      - llm/index.md
      - Attention Is All You Need: llm/attention.md
```

4. 更新分类目录下的 `index.md`

### 数学公式

已配置 MathJax，直接使用 LaTeX：

```markdown
行内：$E = mc^2$
块级：
$$
\frac{\partial L}{\partial w} = 0
$$
```

## 目录结构

```
paper/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── stylesheets/extra.css
│   └── javascripts/mathjax.js
├── mkdocs.yml
├── requirements.txt
├── .github/workflows/deploy.yml
└── .gitignore
```

## 部署

推送至 `main` 分支后，GitHub Actions 自动构建并部署到 GitHub Pages。

首次使用需在仓库 **Settings → Pages** 中将 Source 设为 `gh-pages` 分支。

## 技术栈

- [MkDocs](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [GitHub Pages](https://pages.github.com/)
- [GitHub Actions](https://github.com/features/actions)

## License

MIT License。论文内容版权归原作者所有，本仓库仅提供个人学习笔记。
