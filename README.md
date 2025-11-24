# 🇦🇺 布里斯班英语通 Brisbane English Guide

一个专为在布里斯班生活的华人打造的英语学习 PWA 应用。

## ✨ 功能特点

### 📚 核心功能
- **50+ 实用短语**：涵盖日常生活各个场景
- **分类学习**：交通、购物、餐饮、医疗、问路等 8 大类别
- **语音播报**：澳洲口音真人发音
- **智能搜索**：快速找到需要的短语

### 🎯 增强功能
- **收藏系统**：收藏常用短语，方便复习
- **学习进度**：自动追踪学习进度
- **深色模式**：保护眼睛，夜间也能学
- **语音控制**：调节语速和音量
- **离线支持**：PWA 技术，无网也能用

### 📱 PWA 特性
- ✅ 可安装到手机/电脑桌面
- ✅ 离线访问
- ✅ 快速加载
- ✅ 类原生应用体验

## 🚀 部署到 Vercel

### 方式一：通过 Vercel CLI（推荐）

1. **安装 Vercel CLI**
```bash
npm install -g vercel
```

2. **登录 Vercel**
```bash
vercel login
```

3. **部署项目**
```bash
cd d:/brisbane英语
vercel --prod
```

4. **完成！** Vercel 会自动生成一个访问链接，例如：
   - `https://brisbane-english.vercel.app`

### 方式二：通过 Vercel 网站部署

1. **访问** [Vercel 官网](https://vercel.com)
2. **注册/登录** GitHub 账号
3. **点击** "Add New Project"
4. **导入项目**：
   - 选择 "Import Git Repository"
   - 或直接拖拽项目文件夹
5. **配置项目**：
   - Project Name: `brisbane-english`
   - Framework Preset: `Other`
   - Root Directory: `./`
6. **点击 Deploy** 开始部署
7. **等待 1-2 分钟**，部署完成！

### 方式三：GitHub + Vercel 自动部署

1. **创建 GitHub 仓库**
```bash
cd d:/brisbane英语
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/你的用户名/brisbane-english.git
git push -u origin main
```

2. **在 Vercel 中导入**
   - 访问 [Vercel Dashboard](https://vercel.com/dashboard)
   - 点击 "Import Project"
   - 选择你的 GitHub 仓库
   - 点击 Deploy

3. **自动部署**
   - 每次 push 到 GitHub，Vercel 会自动重新部署
   - 支持预览部署和生产部署

## 📦 项目结构

```
brisbane英语/
├── index.html          # 主应用文件
├── manifest.json       # PWA 配置文件
├── sw.js              # Service Worker（离线支持）
├── vercel.json        # Vercel 部署配置
├── package.json       # 项目配置
├── .gitignore         # Git 忽略文件
└── README.md          # 项目说明
```

## 🎨 使用说明

### 基本操作
1. **浏览短语**：点击分类标签切换不同场景
2. **播放发音**：点击卡片或播放按钮听发音
3. **收藏短语**：点击爱心图标收藏
4. **标记已学**：点击"标记"按钮记录学习进度
5. **搜索短语**：在顶部搜索框输入关键词

### 高级功能
- **调整语速**：使用语音设置中的滑块
- **切换主题**：点击"深色模式"按钮
- **筛选内容**：使用"收藏"和"已学"筛选器
- **离线使用**：首次访问后，即可离线使用

### 安装到桌面
- **iOS**: Safari 浏览器 → 分享 → 添加到主屏幕
- **Android**: Chrome → 菜单 → 安装应用
- **电脑**: Chrome → 地址栏右侧 → 安装

## 🛠️ 本地开发

### 方法一：直接打开
双击 `index.html` 文件即可在浏览器中打开

### 方法二：使用本地服务器（推荐）
```bash
# 使用 Python 3
python -m http.server 8000

# 使用 Node.js serve
npx serve .

# 使用 PHP
php -S localhost:8000
```

然后访问 `http://localhost:8000`

## 📊 数据存储

- **本地存储**：使用 `localStorage` 保存用户数据
- **数据包括**：
  - 收藏列表
  - 学习进度
  - 主题设置
  - 语音设置

## 🔧 自定义配置

### 添加新短语
编辑 `index.html` 中的 `phrasesData` 数组：

```javascript
const phrasesData = [
    {
        chinese: "你的中文",
        english: "Your English",
        category: "🚇 交通"  // 或其他分类
    },
    // ... 更多短语
];
```

### 添加新分类
在 `phrasesData` 中使用新的 `category` 值即可自动创建新分类。

### 修改主题色
在 CSS `:root` 中修改颜色变量：

```css
:root {
    --primary-color: #0056b3;  /* 主色调 */
    --secondary-color: #ffc107; /* 辅助色 */
    /* ... */
}
```

## 🌐 浏览器兼容性

- ✅ Chrome/Edge (推荐)
- ✅ Firefox
- ✅ Safari
- ✅ Opera
- ⚠️ IE 不支持

## 📝 技术栈

- **前端**: HTML5, CSS3, Vanilla JavaScript
- **PWA**: Service Worker, Web App Manifest
- **语音**: Web Speech API
- **存储**: localStorage
- **部署**: Vercel

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License - 可自由使用和修改

## 📮 联系方式

如有问题或建议，欢迎反馈！

---

**🦘 Brisbane English Guide © 2024**  
*让英语学习更简单，让布里斯班生活更轻松！*
