# GEA基站一周年庆祝仪式 - H5邀请函

## 项目简介

这是一个基于原微信小程序转换而来的H5版本邀请函应用，用户可以输入自己的玩家名称，生成个性化的邀请函，并支持分享和下载功能。

## 功能特性

- 📱 **响应式设计** - 适配手机、平板、桌面等各种设备
- 🎨 **精美UI** - 保持原小程序的视觉设计风格
- 💾 **本地存储** - 自动保存用户输入的玩家名称
- 📤 **分享功能** - 支持原生分享API和降级处理
- 📥 **下载功能** - 生成邀请函图片并下载
- ⚡ **快速加载** - 优化的资源加载和页面切换
- 🔒 **隐私保护** - 所有数据仅存储在用户本地

## 文件结构

```
h5/
├── index.html          # 主HTML文件
├── styles.css          # 样式文件
├── script.js           # JavaScript逻辑文件
├── README.md           # 项目说明文档
└── deploy.md           # 部署指南
```

## 技术栈

- **HTML5** - 语义化标签和现代Web标准
- **CSS3** - Flexbox布局、动画效果、响应式设计
- **Vanilla JavaScript** - 原生JS，无第三方依赖
- **Canvas API** - 用于生成邀请函图片
- **Web Share API** - 原生分享功能
- **Local Storage** - 本地数据存储

## 浏览器兼容性

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ iOS Safari 12+
- ✅ Android Chrome 60+

## 快速开始

### 本地预览

1. 确保项目文件结构正确
2. 使用本地服务器运行（推荐）：

```bash
# 使用Python（如果已安装）
python -m http.server 8000
# 或者使用Python 3
python3 -m http.server 8000

# 使用Node.js（如果已安装）
npx serve .

# 使用PHP（如果已安装）
php -S localhost:8000
```

3. 在浏览器中访问 `http://localhost:8000/h5/`

### 直接打开文件

由于使用了相对路径引用图片资源，建议使用本地服务器。如果直接打开HTML文件，图片可能无法正常显示。

## 部署指南

### 1. 静态网站托管平台

#### Vercel（推荐）

1. 注册 [Vercel](https://vercel.com) 账号
2. 安装Vercel CLI：`npm i -g vercel`
3. 在项目根目录运行：`vercel`
4. 按提示完成部署

#### Netlify

1. 注册 [Netlify](https://netlify.com) 账号
2. 拖拽整个项目文件夹到Netlify部署页面
3. 或使用Git连接自动部署

#### GitHub Pages

1. 将代码推送到GitHub仓库
2. 在仓库设置中启用GitHub Pages
3. 选择分支和文件夹
4. 访问生成的URL

### 2. 云服务器部署

#### 阿里云/腾讯云/华为云

1. 购买云服务器（ECS）
2. 安装Nginx或Apache
3. 上传文件到web目录
4. 配置域名和SSL证书

```nginx
# Nginx配置示例
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/html;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # 启用gzip压缩
    gzip on;
    gzip_types text/css application/javascript image/svg+xml;
}
```

### 3. CDN加速

#### 阿里云CDN

1. 开通CDN服务
2. 添加加速域名
3. 配置源站信息
4. 设置缓存规则

#### 腾讯云CDN

1. 开通CDN服务
2. 添加域名
3. 配置回源设置
4. 设置缓存策略

### 4. 小程序Web化

如果需要在微信中使用，可以考虑：

1. **微信公众号** - 将H5页面嵌入公众号菜单
2. **小程序Web-view** - 在小程序中使用web-view组件加载H5页面
3. **企业微信** - 在企业微信应用中使用

## 性能优化建议

### 1. 图片优化

```bash
# 压缩SVG文件
npx svgo images/*.svg

# 优化GIF文件
# 使用在线工具或ImageOptim等软件压缩
```

### 2. 代码压缩

```bash
# 压缩CSS
npx clean-css-cli styles.css -o styles.min.css

# 压缩JavaScript
npx terser script.js -o script.min.js

# 压缩HTML
npx html-minifier index.html -o index.min.html --remove-comments --collapse-whitespace
```

### 3. 缓存策略

```nginx
# Nginx缓存配置
location ~* \.(css|js|png|jpg|jpeg|gif|svg|ico)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

## 自定义配置

### 修改主题色

在 `styles.css` 中搜索 `#E31C77` 并替换为你想要的颜色：

```css
/* 将粉红色主题改为蓝色主题 */
.gold-text {
    color: #007AFF; /* 原来是 #E31C77 */
}
```

### 修改活动信息

在 `index.html` 中找到相应的文本内容进行修改：

```html
<!-- 修改活动名称 -->
<div class="text-center gold-text event-name">你的活动名称</div>

<!-- 修改日期时间 -->
<div class="text-center date">2025年12月31日 （周二）</div>
<div class="text-center time">19:00-22:00</div>
```

### 添加统计代码

在 `index.html` 的 `</head>` 标签前添加：

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>

<!-- 百度统计 -->
<script>
var _hmt = _hmt || [];
(function() {
  var hm = document.createElement("script");
  hm.src = "https://hm.baidu.com/hm.js?你的统计代码";
  var s = document.getElementsByTagName("script")[0]; 
  s.parentNode.insertBefore(hm, s);
})();
</script>
```

## 常见问题

### Q: 图片无法显示？
A: 确保使用HTTP服务器访问，不要直接打开HTML文件。检查图片路径是否正确。

### Q: 分享功能不工作？
A: Web Share API需要HTTPS环境。在本地测试时可能不可用，部署到HTTPS域名后即可正常使用。

### Q: 下载功能失败？
A: 确保浏览器支持Canvas API和下载功能。某些移动浏览器可能有限制。

### Q: 在微信中无法分享？
A: 微信内置浏览器有特殊限制，建议使用微信JS-SDK或引导用户在外部浏览器打开。

## 技术支持

如果在部署过程中遇到问题，可以：

1. 检查浏览器控制台的错误信息
2. 确认所有文件路径正确
3. 验证服务器配置
4. 测试网络连接

## 更新日志

### v1.0.0 (2024-12-19)
- ✨ 初始版本发布
- 🎨 完整的UI界面
- 📱 响应式设计
- 📤 分享功能
- 📥 下载功能
- 💾 本地存储

## 许可证

本项目仅供学习和个人使用。