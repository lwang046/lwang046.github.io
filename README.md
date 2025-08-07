# 隐私政策网站

一个现代化、响应式的隐私政策网站，使用HTML、CSS和JavaScript构建，专为GitHub Pages部署设计。

## 🌟 特性

### 设计特性
- **现代化UI设计** - 采用渐变背景、卡片布局和优雅的动画效果
- **完全响应式** - 在所有设备上都能完美显示（桌面、平板、手机）
- **无障碍设计** - 支持键盘导航和屏幕阅读器
- **流畅动画** - 滚动动画、悬停效果和页面过渡

### 功能特性
- **固定导航栏** - 滚动时保持可见，带有毛玻璃效果
- **平滑滚动** - 点击导航链接平滑滚动到对应章节
- **联系表单** - 完整的联系表单，包含验证和通知系统
- **移动端菜单** - 响应式汉堡菜单，适配移动设备
- **返回顶部按钮** - 滚动时自动显示/隐藏
- **通知系统** - 表单提交状态反馈

### 内容章节
- 📋 **政策概述** - 隐私政策的基本信息和范围
- 📊 **信息收集** - 详细说明收集的个人信息类型
- 🔧 **信息使用** - 如何使用收集的信息
- 🛡️ **信息保护** - 数据安全措施和保护方法
- ⚖️ **用户权利** - 用户对个人信息的权利
- 📞 **联系我们** - 联系方式和反馈表单

## 🚀 快速开始

### 本地预览
1. 克隆或下载项目文件
2. 在浏览器中打开 `index.html` 文件
3. 或者使用本地服务器：
   ```bash
   # 使用Python
   python -m http.server 8000
   
   # 使用Node.js
   npx serve .
   ```

### GitHub Pages部署

#### 方法一：直接部署
1. 将项目文件上传到GitHub仓库
2. 进入仓库设置 → Pages
3. 选择部署源为 "Deploy from a branch"
4. 选择分支（通常是 `main` 或 `master`）
5. 保存设置，等待部署完成

#### 方法二：使用GitHub Actions（推荐）
1. 创建 `.github/workflows/deploy.yml` 文件：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: .
```

## 📁 项目结构

```
privacy-policy-website/
├── index.html          # 主页面文件
├── styles.css          # 样式文件
├── script.js           # JavaScript功能
├── README.md           # 项目说明
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions部署配置
```

## 🎨 自定义

### 修改内容
- 编辑 `index.html` 中的文本内容
- 更新联系信息（邮箱、电话、地址）
- 修改公司名称和版权信息

### 修改样式
- 编辑 `styles.css` 中的颜色变量
- 调整字体、间距和布局
- 自定义动画效果

### 添加功能
- 在 `script.js` 中添加新的交互功能
- 集成第三方服务（如Google Analytics）
- 添加多语言支持

## 🔧 技术栈

- **HTML5** - 语义化标记
- **CSS3** - 现代样式和动画
- **JavaScript (ES6+)** - 交互功能
- **Google Fonts** - Inter字体
- **GitHub Pages** - 静态网站托管

## 📱 浏览器支持

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🤝 贡献

欢迎提交Issue和Pull Request来改进这个项目！

### 开发指南
1. Fork项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开Pull Request

## 📄 许可证

本项目采用MIT许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 📞 支持

如果您在使用过程中遇到问题，请：
1. 查看 [Issues](../../issues) 页面
2. 创建新的Issue描述问题
3. 或者发送邮件到：support@example.com

---

**注意**：这是一个示例隐私政策网站，在实际使用前请根据您的具体需求修改内容和法律条款。
