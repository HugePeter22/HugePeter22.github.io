# 我的个人博客

这是一个使用 GitHub Pages 搭建的静态博客网站。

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

## 部署到 GitHub Pages

### 方法一：使用 username.github.io 仓库（推荐）

1. **创建 GitHub 仓库**
   - 在 GitHub 上创建一个新仓库
   - 仓库名必须是：`你的用户名.github.io`
   - 例如：如果你的用户名是 `zhangsan`，仓库名就是 `zhangsan.github.io`

2. **推送代码到 GitHub**
   ```bash
   # 进入项目目录
   cd my-blog

   # 添加所有文件到暂存区
   git add .

   # 提交更改
   git commit -m "Initial commit: 创建个人博客"

   # 确保在 main 分支
   git branch -M main

   # 添加远程仓库（替换为你的仓库地址）
   git remote add origin https://github.com/你的用户名/你的用户名.github.io.git

   # 推送到 GitHub
   git push -u origin main
   ```

3. **自动上线**
   - 推送成功后，等待几分钟
   - 你的网站会自动在 `https://你的用户名.github.io` 上线
   - 无需额外配置！

### 方法二：使用普通仓库名

1. **创建 GitHub 仓库**
   - 在 GitHub 上创建一个新仓库
   - 仓库名可以是任意名称，例如：`my-blog`

2. **推送代码到 GitHub**
   ```bash
   cd my-blog
   git add .
   git commit -m "Initial commit: 创建个人博客"
   git branch -M main
   git remote add origin https://github.com/你的用户名/my-blog.git
   git push -u origin main
   ```

3. **启用 GitHub Pages**
   - 在 GitHub 仓库页面，点击 **Settings**（设置）
   - 在左侧菜单中找到 **Pages**
   - 在 **Source** 部分，选择 **main** 分支
   - 点击 **Save**（保存）
   - 等待几分钟，你的网站会在 `https://你的用户名.github.io/my-blog` 上线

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
