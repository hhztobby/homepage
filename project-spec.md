# 个人主页项目需求文档 (Project Specification)

## 1. 项目概况
- **框架**: Hugo (建议使用 extended 版本)
- **主题**: Anatole (https://github.com/lxndrblz/anatole)
- **托管平台**: GitHub Pages
- **部署方式**: GitHub Actions (自动化构建)
- **域名**: 默认 GitHub 域名 (username.github.io)

## 2. 核心功能与结构
- **语言支持**: 中英双语 (Multilingual: EN, ZH-CN)
- **核心板块**:
  - 个人简历: 菜单项直接链接到静态 PDF 文件 (`/resume.pdf`)
  - 文章分享: 支持 Markdown 写作，包含心得与文章列表
- **交互功能**:
  - 评论系统: 集成 Giscus (基于 GitHub Discussions)
  - 社交链接: 集成 GitHub, LinkedIn 链接
- **视觉风格**: 现代感、极简排版 (由 Anatole 主题驱动)

## 3. 技术细节要求
- **配置文件**: 使用 `hugo.toml` 或 `config.toml` 进行多语言菜单和社交图标配置。
- **目录结构**: 
  - 简历文件存放在 `static/resume.pdf`。
  - 评论系统需在主题模板中正确挂载 Giscus 代码片段。
- **CI/CD**: 编写 `.github/workflows/hugo.yml` 以支持代码推送后自动部署到 `gh-pages` 分支或直接通过 Actions 部署。

## 4. 初始内容信息
- **站长姓名**: Hongzheng Hu
- **站点标题**: Hongzheng Hu's Space