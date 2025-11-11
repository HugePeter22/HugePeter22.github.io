# 我的私人博客

这是一个私密的个人博客网站，只有我可以访问。

## 项目结构

```
my-blog/
├── index.html          # 首页
├── blog.html          # 文章列表页
├── styles.css         # 全局样式
├── posts/            # 博客文章目录
│   ├── first-post.html
│   ├── web-development.html
│   └── github-pages.html
└── README.md         # 项目说明
```

## 部署为私人网页（只有你可以访问）

**重要提示**：GitHub Pages 的免费版本只支持公开网站。要创建私人博客，你需要：

### 选项 1：GitHub Pro + Private Repository（推荐）

1. **升级到 GitHub Pro**
   - 访问：https://github.com/settings/billing/summary
   - 升级到 GitHub Pro（学生免费，其他用户约 $4/月）
   - Pro 版本支持私有仓库使用 GitHub Pages

2. **创建私有仓库**
   - 访问：https://github.com/new
   - 仓库名：`HugePeter22.github.io` 或任意名称
   - **重要**：选择 **Private**（私有）
   - 点击 "Create repository"

3. **推送代码**
   ```bash
   cd C:\my-blog
   git push -u origin main
   ```

4. **启用 GitHub Pages（私有访问）**
   - 进入仓库 Settings → Pages
   - Source 选择 `main` 分支
   - Visibility 选择 **Private**（只有你能访问）
   - 保存后网站只有你登录 GitHub 后才能访问

### 选项 2：本地运行（完全私密）

如果不想使用 GitHub Pages，可以只在本地电脑运行博客：

```bash
# 进入博客目录
cd C:\my-blog

# 使用 Python 启动本地服务器
python -m http.server 8000
```

然后在浏览器访问：`http://localhost:8000`

**优点**：
- 完全私密，只在你的电脑上
- 无需付费
- 无需 GitHub Pro

**缺点**：
- 只能在本地电脑访问
- 需要手动启动服务器

### 选项 3：使用密码保护的静态托管服务

使用其他支持密码保护的服务：
- **Vercel**：免费，支持密码保护
- **Netlify**：免费，支持基本认证
- **Cloudflare Pages**：免费，可配置访问规则

## 更新博客内容

### 添加新文章

1. 在 `posts/` 目录下创建新的 HTML 文件
2. 在 `index.html` 和 `blog.html` 中添加文章链接
3. 提交并推送更改：
   ```bash
   git add .
   git commit -m "添加新文章：文章标题"
   git push
   ```

### 修改样式

1. 编辑 `styles.css` 文件
2. 提交并推送更改：
   ```bash
   git add styles.css
   git commit -m "更新网站样式"
   git push
   ```

## 自定义域名（可选）

如果你有自己的域名，可以绑定到 GitHub Pages：

1. 在仓库根目录创建 `CNAME` 文件，内容为你的域名：
   ```
   blog.example.com
   ```

2. 在域名提供商处添加 DNS 记录：
   - 添加 CNAME 记录，指向 `你的用户名.github.io`
   - 或添加 A 记录，指向 GitHub Pages 的 IP 地址

3. 推送 CNAME 文件到 GitHub
4. 在仓库的 Settings → Pages 中验证自定义域名

## 本地预览

如果想在本地预览网站，可以使用简单的 HTTP 服务器：

### 使用 Python（如果已安装）
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

然后在浏览器中访问 `http://localhost:8000`

### 使用 Node.js（如果已安装）
```bash
# 安装 http-server
npm install -g http-server

# 启动服务器
http-server
```

## 技术栈

- HTML5
- CSS3
- 纯静态网站，无需构建工具
- GitHub Pages 托管

## 特性

- 响应式设计，支持手机和平板访问
- 简洁美观的界面
- 快速加载
- 免费托管
- 支持自定义域名

## 常见问题

### Q: 推送后网站没有更新？
A: 等待几分钟，GitHub Pages 需要时间构建和部署。可以在仓库的 Actions 标签查看构建状态。

### Q: 网站显示 404 错误？
A: 检查仓库名是否正确，确保 index.html 文件在根目录。

### Q: 如何查看网站访问统计？
A: 可以使用 Google Analytics 或其他第三方统计服务。

## 进一步改进建议

- 添加评论系统（如 Giscus、Utterances）
- 添加搜索功能
- 集成 RSS 订阅
- 添加深色模式
- 使用 Jekyll 或其他静态网站生成器
- 添加文章标签和分类

## 参考资源

- [GitHub Pages 官方文档](https://docs.github.com/pages)
- [HTML 教程 - MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTML)
- [CSS 教程 - MDN](https://developer.mozilla.org/zh-CN/docs/Web/CSS)

## 许可证

MIT License - 你可以自由使用和修改这个模板！

---

祝你搭建博客顺利！如有问题，欢迎提 Issue。
