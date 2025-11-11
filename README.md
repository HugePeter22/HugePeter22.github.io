# 我的个人博客

这是一个使用 GitHub Pages 搭建的个人博客网站。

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

### 步骤 1：创建 GitHub 仓库

1. 访问：https://github.com/new
2. 填写信息：
   - **Repository name**：`HugePeter22.github.io`（必须完全一致）
   - **Description**：我的个人博客
   - **Public**：选择 Public（公开）
   - ⚠️ **不要勾选** "Add a README file"、".gitignore" 或 "license"
3. 点击 **Create repository**

### 步骤 2：推送代码

创建仓库后，在命令行运行：

```bash
cd C:\my-blog
git push -u origin main
```

推送时会要求输入凭据：
- **Username**：`HugePeter22`
- **Password**：使用 Personal Access Token（不是 GitHub 密码）

#### 如何获取 Personal Access Token：
1. 访问：https://github.com/settings/tokens/new
2. Note：填写 "Blog deployment"
3. Expiration：选择过期时间（建议 90 days）
4. 勾选权限：`repo`（全部子选项）
5. 点击 **Generate token**
6. **立即复制** token（只显示一次）

### 步骤 3：等待上线

- 推送成功后，等待 1-3 分钟
- 你的博客会自动在 `https://hugepeter22.github.io` 上线
- 无需额外配置！

### 验证部署状态

在仓库页面：
- 点击 **Actions** 标签查看构建进度
- 构建成功后即可访问你的博客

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
